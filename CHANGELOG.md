# Changelog

This is a fork maintained for the Zuma companion app; it is not published
to pub.dev. The app consumes it as a path dependency on this repo's
submodule, so the app's gitlink is what pins it, not a version here.

## Unreleased

* Require Flutter 3.44/Dart 3.12.
* Compile against the Android 36 SDK.
* Drop the Kotlin Gradle Plugin in favour of built-in Kotlin, per
  https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin.
* Rename the android package from com.projexe to
  ai.zuma.flutter.login_with_amazon, matching the namespace.

## 0.0.1

* Login with Amazon SDK 3.1.6.
* `login()`, `logout()`, `getAccessToken()` and `getAuthCode()` over a
  method channel, plus the `LwaButton` widget.
