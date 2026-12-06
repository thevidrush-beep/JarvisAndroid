# JARVIS Android — early native foundation

A native Kotlin Android application foundation targeting Android 8.0+ (API 26+) and tested-device target Android 12 compatibility. It uses no Python server and makes AI requests directly from the installed app.

## Implemented in this source snapshot

- Native Android launcher app and dark JARVIS-style chat UI.
- Gemini `generateContent` API integration.
- OpenAI-compatible chat-completions integration with configurable base URL (usable with providers that expose that API shape).
- Provider/model/endpoint settings.
- API key encrypted with AES-GCM using Android Keystore; key material is not stored in source.
- Android speech-recognition intent for voice input.
- Device status readout (battery, Android version, manufacturer/model, app-storage filesystem free space).
- GitHub Actions workflow for debug/release APK builds and GitHub Releases on version tags.

## Important scope disclosure

This is an **early build foundation**, not the complete JARVIS specification. It does not yet implement streaming responses, attachment ingestion, image input, conversation database/search/export, multi-key rotation, automatic provider failover, background wake-word listening, TTS response playback controls, notification access, accessibility service, flashlight/volume/brightness controls, app launching, advanced permission dashboard, or user-editable long-term memory. Do not represent those features as implemented. They need separate development and device testing.

## Build in GitHub Actions (no Android Studio on your phone)

1. Create a GitHub repository named `JarvisAndroid` under your account.
2. Upload the complete contents of this folder to the repository root (including `.github/workflows/android.yml`).
3. Open **Actions** and enable workflows if GitHub asks.
4. Push to `main` or run **Android APK Build and Release** manually. The workflow uploads debug and release APKs as a 30-day workflow artifact.
5. To publish a reusable release asset, create and push a version tag, for example:

   ```bash
   git tag v0.1.0
   git push origin v0.1.0
   ```

   The workflow creates a GitHub Release and attaches the APKs. A reusable URL then follows this pattern:

   `https://github.com/OWNER/REPOSITORY/releases/latest/download/app-release.apk`

   Replace OWNER/REPOSITORY only after the real repository exists. The URL is not valid before a release and matching asset are published.

## Local build requirements

- JDK 17
- Android SDK Platform 35 and Android Build Tools installed
- Gradle 8.9

Then run:

```bash
gradle assembleDebug assembleRelease
```

APK output paths:

- `app/build/outputs/apk/debug/app-debug.apk`
- `app/build/outputs/apk/release/app-release.apk`

## Provider setup

In the app, select a provider, enter its exact model ID and API key, and enter its OpenAI-compatible API base URL where applicable. Gemini uses its own endpoint and ignores the base URL. Provider names in the selector are labels; compatibility depends on the provider's currently supported API format and endpoint. API usage may incur charges or rate limits.

## Signing

A normal branch build uses a debug signing key for testing only. A version-tag release (`v*`) requires a persistent keystore configured as GitHub Actions secrets: `ANDROID_KEYSTORE_BASE64`, `ANDROID_KEYSTORE_PASSWORD`, `ANDROID_KEY_ALIAS`, and `ANDROID_KEY_PASSWORD`. The workflow decodes the key only inside the runner and signs the release APK with it. Generate a dedicated release keystore, convert it to Base64 locally, add the four secrets in repository Settings → Secrets and variables → Actions, and keep a secure offline backup. Never commit the keystore or passwords. Losing the signing key can prevent seamless updates to the installed app. The workflow intentionally fails a version-tag release if these secrets are missing.

## Security notes

- The API key is encrypted at rest using Android Keystore AES-GCM on the device.
- Network requests use HTTPS endpoints.
- API requests send chat history to the selected AI provider. Do not send sensitive content unless you trust that provider and understand its privacy terms.
- Android may require a speech-recognition service for microphone input. The app does not continuously listen in the background.

## Verification status

This source was generated in an environment with JDK 21 but without Android SDK, Gradle, or outbound network access. Therefore it has **not been compiled, installed, or tested** in this environment. GitHub Actions is included but has not been run. The source is a coherent first implementation, not a verified APK or a complete feature-equivalent implementation of the full original prompt.
