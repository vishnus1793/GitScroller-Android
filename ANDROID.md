# GitScroller Android

Android version of the GitScroller/RepoReel React Vite application using Capacitor 7. The web UI, GitHub repository search, filtering, theme selection and scrolling are preserved. GitHub API access still requires an internet connection and is subject to GitHub API rate limits.

## Requirements
- Node.js 20+ and npm
- JDK 17 or later
- Android SDK installed and configured (`ANDROID_HOME` or `ANDROID_SDK_ROOT`)
- Android Studio or Android Gradle tooling

## Run
```bash
npm ci
npm run build
npx cap sync android
npx cap open android
```

## CLI APK build
```bash
npm run build
npx cap sync android
cd android
./gradlew assembleDebug
# APK: app/build/outputs/apk/debug/app-debug.apk
```

## Install on connected device
```bash
adb devices
adb install -r android/app/build/outputs/apk/debug/app-debug.apk
```

## Notes
The Android shell uses a WebView running locally bundled website assets. It is a genuine installable Android application, but not a Kotlin/Jetpack Compose rewrite. Native UI migrations can be undertaken separately.
