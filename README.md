name: Build Jarvis APK
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: 8.7
      - name: Accept Android licenses
        run: yes | sdkmanager --licenses > /dev/null || true
      - name: Write project files
        run: |
          mkdir -p app
          cat > app/build.gradle.kts <<'JARVIS_EOF'
          plugins {
              id("com.android.application")
              id("org.jetbrains.kotlin.android")
          }

          android {
              namespace = "com.jarvis.assistant"
              compileSdk = 34

              defaultConfig {
                  applicationId = "com.jarvis.assistant"
                  minSdk = 26
                  targetSdk = 34
                  versionCode = 1
                  versionName = "1.0"
              }

              buildTypes {
                  release {
                      isMinifyEnabled = false
                  }
              }
              compileOptions {
                  sourceCompatibility = JavaVersion.VERSION_17
                  targetCompatibility = JavaVersion.VERSION_17
              }
              kotlinOptions {
                  jvmTarget = "17"
              }
          }
          JARVIS_EOF
          mkdir -p app/src/main
          cat > app/src/main/AndroidManifest.xml <<'JARVIS_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.CALL_PHONE" />
              <uses-permission android:name="android.permission.READ_CONTACTS" />
              <uses-permission android:name="android.permission.SET_ALARM" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
              <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />

              <queries>
                  <intent>
                      <action android:name="android.intent.action.MAIN" />
                      <category android:name="android.intent.category.LAUNCHER" />
                  </intent>
                  <intent>
                      <action android:name="android.speech.RecognitionService" />
                  </intent>
              </queries>

              <application
                  android:allowBackup="false"
                  android:label="@string/app_name"
                  android:theme="@android:style/Theme.Material.NoActionBar">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true"
                      android:windowSoftInputMode="adjustResize">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                      <intent-filter>
                          <action android:name="android.intent.action.ASSIST" />
                          <category android:name="android.intent.category.DEFAULT" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".JarvisService"
                      android:exported="false"
                      android:foregroundServiceType="microphone" />

                  <!-- Lets Jarvis be chosen as the phone's default digital assistant -->
                  <service
                      android:name=".JarvisVoiceService"
                      android:exported="true"
                      android:permission="android.permission.BIND_VOICE_INTERACTION">
                      <meta-data
                          android:name="android.voice_interaction"
                          android:resource="@xml/voice_interaction_service" />
                      <intent-filter>
                          <action android:name="android.service.voice.VoiceInteractionService" />
                      </intent-filter>
                  </service>
                  <service
                      android:name=".JarvisSessionService"
                      android:exported="true"
                      android:permission="android.permission.BIND_VOICE_INTERACTION" />
                  <service
                      android:name=".JarvisRecognitionStub"
                      android:exported="true" />
              </application>
          </manifest>
          JARVIS_EOF
          mkdir -p app/src/main/java/com/jarvis/assistant
          cat > app/src/main/java/com/jarvis/assistant/Actions.kt <<'JARVIS_EOF'
          package com.jarvis.assistant

          import android.Manifest
          import android.app.SearchManager
          import android.content.Context
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.hardware.camera2.CameraCharacteristics
          import android.hardware.camera2.CameraManager
          import android.media.AudioManager
          import android.net.Uri
          import android.os.BatteryManager
          import android.provider.AlarmClock
          import android.provider.ContactsContract
          import android.provider.MediaStore
          import android.provider.Settings
          import org.json.JSONObject
          import java.text.SimpleDateFormat
          import java.util.Date
          import java.util.Locale

          class Res(val ok: Boolean, val msg: String)

          /** Everything Jarvis can actually do on the phone. */
          object Actions {
              private fun go(ctx: Context, i: Intent): Boolean = try {
                  i.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
                  ctx.startActivity(i)
                  true
              } catch (e: Exception) {
                  false
              }

              private fun enc(s: String): String = Uri.encode(s)

              fun run(ctx: Context, a: JSONObject): Res = try {
                  dispatch(ctx, a)
              } catch (e: Exception) {
                  Res(false, "That action failed.")
              }

              private fun dispatch(ctx: Context, a: JSONObject): Res {
                  return when (a.optString("type")) {
                      "open_app" -> openApp(ctx, a.optString("name"))
                      "call" -> call(ctx, a.optString("contact", a.optString("number")))
                      "sms" -> sms(ctx, a.optString("to"), a.optString("body"))
                      "alarm" -> alarm(ctx, a.optInt("hour"), a.optInt("minute"), a.optString("label"))
                      "timer" -> timer(ctx, a.optInt("seconds"), a.optString("label"))
                      "flashlight" -> torch(ctx, a.optBoolean("on", true))
                      "volume" -> volume(ctx, a.optString("direction"), a.optInt("percent", -1))
                      "navigate" -> navigate(ctx, a.optString("query"))
                      "play_music" -> playMusic(ctx, a.optString("query"))
                      "youtube" -> url(ctx, "https://www.youtube.com/results?search_query=" + enc(a.optString("query")), "Opening YouTube.")
                      "search_web" -> url(ctx, "https://www.google.com/search?q=" + enc(a.optString("query")), "Searching.")
                      "open_url" -> {
                          val u = a.optString("url")
                          if (u.startsWith("https://")) url(ctx, u, "Opening it.") else Res(false, "I only open secure links.")
                      }
                      "settings" -> settings(ctx, a.optString("page"))
                      "camera" -> if (go(ctx, Intent(MediaStore.INTENT_ACTION_STILL_IMAGE_CAMERA))) Res(true, "Opening the camera.") else Res(false, "I couldn't open the camera.")
                      else -> Res(false, "I don't know how to do that yet.")
                  }
              }

              private fun url(ctx: Context, u: String, ok: String): Res =
                  if (go(ctx, Intent(Intent.ACTION_VIEW, Uri.parse(u)))) Res(true, ok) else Res(false, "I couldn't open that.")

              fun openApp(ctx: Context, name: String): Res {
                  val q = name.lowercase(Locale.ROOT).trim()
                  if (q.isEmpty()) return Res(false, "Which app?")
                  val pm = ctx.packageManager
                  val main = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
                  val apps = pm.queryIntentActivities(main, 0)
                  fun label(i: Int): String = apps[i].loadLabel(pm).toString().lowercase(Locale.ROOT)
                  var best = -1
                  for (i in apps.indices) if (label(i) == q) { best = i; break }
                  if (best < 0) for (i in apps.indices) if (label(i).contains(q)) { best = i; break }
                  if (best < 0) for (i in apps.indices) if (label(i).length > 2 && q.contains(label(i))) { best = i; break }
                  if (best < 0) return Res(false, "I couldn't find an app called $name.")
                  val launch = pm.getLaunchIntentForPackage(apps[best].activityInfo.packageName)
                      ?: return Res(false, "I couldn't open $name.")
                  return if (go(ctx, launch)) Res(true, "Opening ${apps[best].loadLabel(pm)}.") else Res(false, "I couldn't open $name.")
              }

              private fun lookupContact(ctx: Context, name: String): String? {
                  if (ctx.checkSelfPermission(Manifest.permission.READ_CONTACTS) != PackageManager.PERMISSION_GRANTED) return null
                  val c = ctx.contentResolver.query(
                      ContactsContract.CommonDataKinds.Phone.CONTENT_URI,
                      arrayOf(ContactsContract.CommonDataKinds.Phone.NUMBER),
                      ContactsContract.CommonDataKinds.Phone.DISPLAY_NAME + " LIKE ?",
                      arrayOf("%$name%"),
                      null
                  ) ?: return null
                  c.use {
                      if (it.moveToFirst()) return it.getString(0)
                  }
                  return null
              }

              private fun resolveNumber(ctx: Context, target: String): String? {
                  val digits = target.filter { it.isDigit() || it == '+' }
                  val hasLetters = target.any { it.isLetter() }
                  if (!hasLetters && digits.length >= 5) return digits
                  return lookupContact(ctx, target.trim())
              }

              fun call(ctx: Context, target: String): Res {
                  if (target.isBlank()) return Res(false, "Who should I call?")
                  val number = resolveNumber(ctx, target) ?: return Res(false, "I couldn't find $target in your contacts.")
                  val granted = ctx.checkSelfPermission(Manifest.permission.CALL_PHONE) == PackageManager.PERMISSION_GRANTED
                  val action = if (granted) Intent.ACTION_CALL else Intent.ACTION_DIAL
                  return if (go(ctx, Intent(action, Uri.parse("tel:" + enc(number))))) Res(true, "Calling $target.") else Res(false, "I couldn't place the call.")
              }

              private fun sms(ctx: Context, to: String, body: String): Res {
                  val number = resolveNumber(ctx, to) ?: return Res(false, "I couldn't find $to in your contacts.")
                  val i = Intent(Intent.ACTION_SENDTO, Uri.parse("smsto:" + enc(number)))
                  i.putExtra("sms_body", body)
                  return if (go(ctx, i)) Res(true, "Message ready for $to. Tap send.") else Res(false, "I couldn't open messages.")
              }

              fun alarm(ctx: Context, hour: Int, minute: Int, label: String): Res {
                  val i = Intent(AlarmClock.ACTION_SET_ALARM)
                  i.putExtra(AlarmClock.EXTRA_HOUR, hour)
                  i.putExtra(AlarmClock.EXTRA_MINUTES, minute)
                  i.putExtra(AlarmClock.EXTRA_MESSAGE, label.ifBlank { "Jarvis alarm" })
                  i.putExtra(AlarmClock.EXTRA_SKIP_UI, true)
                  val shown = String.format(Locale.getDefault(), "%02d:%02d", hour, minute)
                  return if (go(ctx, i)) Res(true, "Alarm set for $shown.") else Res(false, "I couldn't set the alarm.")
              }

              fun timer(ctx: Context, seconds: Int, label: String): Res {
                  if (seconds < 1) return Res(false, "How long should the timer run?")
                  val i = Intent(AlarmClock.ACTION_SET_TIMER)
                  i.putExtra(AlarmClock.EXTRA_LENGTH, seconds)
                  i.putExtra(AlarmClock.EXTRA_MESSAGE, label.ifBlank { "Jarvis timer" })
                  i.putExtra(AlarmClock.EXTRA_SKIP_UI, true)
                  val spoken = when {
                      seconds % 3600 == 0 -> (seconds / 3600).toString() + " hour"
                      seconds % 60 == 0 -> (seconds / 60).toString() + " minute"
                      else -> "$seconds second"
                  }
                  return if (go(ctx, i)) Res(true, "Timer set for $spoken.") else Res(false, "I couldn't set the timer.")
              }

              fun torch(ctx: Context, on: Boolean): Res {
                  val cm = ctx.getSystemService(Context.CAMERA_SERVICE) as CameraManager
                  var id: String? = null
                  for (cid in cm.cameraIdList) {
                      if (cm.getCameraCharacteristics(cid).get(CameraCharacteristics.FLASH_INFO_AVAILABLE) == true) { id = cid; break }
                  }
                  if (id == null) return Res(false, "This phone has no flashlight.")
                  cm.setTorchMode(id, on)
                  return Res(true, if (on) "Flashlight on." else "Flashlight off.")
              }

              fun volume(ctx: Context, direction: String, percent: Int): Res {
                  val am = ctx.getSystemService(Context.AUDIO_SERVICE) as AudioManager
                  val max = am.getStreamMaxVolume(AudioManager.STREAM_MUSIC)
                  if (percent in 0..100) {
                      am.setStreamVolume(AudioManager.STREAM_MUSIC, max * percent / 100, AudioManager.FLAG_SHOW_UI)
                      return Res(true, "Volume at $percent percent.")
                  }
                  when (direction) {
                      "up" -> am.adjustStreamVolume(AudioManager.STREAM_MUSIC, AudioManager.ADJUST_RAISE, AudioManager.FLAG_SHOW_UI)
                      "down" -> am.adjustStreamVolume(AudioManager.STREAM_MUSIC, AudioManager.ADJUST_LOWER, AudioManager.FLAG_SHOW_UI)
                      "mute" -> am.setStreamVolume(AudioManager.STREAM_MUSIC, 0, AudioManager.FLAG_SHOW_UI)
                      "max" -> am.setStreamVolume(AudioManager.STREAM_MUSIC, max, AudioManager.FLAG_SHOW_UI)
                      else -> return Res(false, "Up or down?")
                  }
                  return Res(true, "Done.")
              }

              fun navigate(ctx: Context, query: String): Res {
                  if (query.isBlank()) return Res(false, "Where to?")
                  val nav = Intent(Intent.ACTION_VIEW, Uri.parse("google.navigation:q=" + enc(query)))
                  nav.setPackage("com.google.android.apps.maps")
                  if (go(ctx, nav)) return Res(true, "Navigating to $query.")
                  return if (go(ctx, Intent(Intent.ACTION_VIEW, Uri.parse("geo:0,0?q=" + enc(query))))) Res(true, "Showing $query on the map.") else Res(false, "I couldn't open maps.")
              }

              fun playMusic(ctx: Context, query: String): Res {
                  if (query.isBlank()) return Res(false, "What should I play?")
                  val i = Intent(MediaStore.INTENT_ACTION_MEDIA_PLAY_FROM_SEARCH)
                  i.putExtra(MediaStore.EXTRA_MEDIA_FOCUS, "vnd.android.cursor.item/*")
                  i.putExtra(SearchManager.QUERY, query)
                  if (go(ctx, i)) return Res(true, "Playing $query.")
                  return url(ctx, "https://www.youtube.com/results?search_query=" + enc(query), "Searching YouTube for $query.")
              }

              private fun settings(ctx: Context, page: String): Res {
                  val action = when (page) {
                      "wifi" -> if (android.os.Build.VERSION.SDK_INT >= 29) Settings.Panel.ACTION_INTERNET_CONNECTIVITY else Settings.ACTION_WIFI_SETTINGS
                      "bluetooth" -> Settings.ACTION_BLUETOOTH_SETTINGS
                      "display" -> Settings.ACTION_DISPLAY_SETTINGS
                      "sound" -> Settings.ACTION_SOUND_SETTINGS
                      "battery" -> Settings.ACTION_BATTERY_SAVER_SETTINGS
                      "location" -> Settings.ACTION_LOCATION_SOURCE_SETTINGS
                      "airplane" -> Settings.ACTION_AIRPLANE_MODE_SETTINGS
                      else -> Settings.ACTION_SETTINGS
                  }
                  return if (go(ctx, Intent(action))) Res(true, "Opening settings.") else Res(false, "I couldn't open settings.")
              }

              fun batteryPercent(ctx: Context): Int {
                  val bm = ctx.getSystemService(Context.BATTERY_SERVICE) as BatteryManager
                  return bm.getIntProperty(BatteryManager.BATTERY_PROPERTY_CAPACITY)
              }
          }

          /** Instant offline commands. Anything not matched here goes to Claude. */
          object Local {
              private val unit = """(second|sec|minute|min|hour|hr)"""

              private fun seconds(n: Int, u: String): Int = when {
                  u.startsWith("h") -> n * 3600
                  u.startsWith("m") -> n * 60
                  else -> n
              }

              fun tryHandle(ctx: Context, raw: String): String? {
                  val t = raw.lowercase(Locale.ROOT).trim().trimEnd('.', '!', '?', ',')
                  if (t.isEmpty()) return null

                  if (Regex("""^(what'?s? ?(is )?)?(the )?(current )?time( is it)?( now)?$|^what time is it( now)?$""").containsMatchIn(t)) {
                      return "It's " + SimpleDateFormat("h:mm a", Locale.getDefault()).format(Date())
                  }
                  if (t.length < 30 && (Regex("""\bdate\b""").containsMatchIn(t) || t.contains("what day"))) {
                      return "Today is " + SimpleDateFormat("EEEE, d MMMM", Locale.getDefault()).format(Date())
                  }
                  if (t.contains("battery") && t.length < 40) {
                      return "Battery is at " + Actions.batteryPercent(ctx) + " percent."
                  }

                  if (t.contains("timer")) {
                      val m = Regex("""timer\s+(?:for\s+)?(\d+)\s*""" + unit).find(t)
                          ?: Regex("""(\d+)[ -]?""" + unit + """\w*\s+timer""").find(t)
                      if (m != null) {
                          return Actions.timer(ctx, seconds(m.groupValues[1].toInt(), m.groupValues[2]), "").msg
                      }
                  }
                  if (t.contains("alarm")) {
                      val m = Regex("""alarm\s+(?:for|at)\s+(\d{1,2})(?:[: ](\d{2}))?\s*(am|pm|a m|p m)?""").find(t)
                      if (m != null) {
                          var h = m.groupValues[1].toInt()
                          val min = if (m.groupValues[2].isEmpty()) 0 else m.groupValues[2].toInt()
                          val ap = m.groupValues[3]
                          if (ap.startsWith("p") && h < 12) h += 12
                          if (ap.startsWith("a") && h == 12) h = 0
   
