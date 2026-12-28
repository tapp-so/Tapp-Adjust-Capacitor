# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0-alpha.3] - 2026-12-28

### Changed

- Bumped the iOS native pins to Tapp `1.1.26`, Tapp-Adjust `1.1.30` and Tapp-Networking `1.1.8` for Swift Package Manager and CocoaPods. These native versions give SDK errors readable descriptions, for example when Tapp rejects the credentials (HTTP 401).
- Bumped the Adjust iOS SDK from `5.0.1` to `5.8.2`, and the Adjust signature SDK from `3.47.0` to `5.8.0`, which Adjust `5.8.2` requires. Android is unchanged (`adjust-android` `5.0.0`, signature `3.47.0`).
- CocoaPods only: these versions are published only to the `tapp-so/Specs` repo. Apps must add `source 'https://github.com/tapp-so/Specs.git'` followed by `source 'https://cdn.cocoapods.org/'` to their Podfile. Swift Package Manager apps need no change.

### Fixed

- iOS: Adjust events tracked before the Adjust SDK is initialized are queued and sent once it is, instead of being dropped.
- iOS: From the second launch on, Adjust is initialized from the cached app token without waiting for the network.
- iOS: Adjust console logging is suppressed in production.
- iOS: `shouldProcess` and `fetchLinkData` apply the same check: a `tapp.so` host and an `adj_t` parameter.
- iOS: Deferred link data is stored even when no listener is set, so `fetchOriginLinkData` can return it.

## [0.1.0-alpha.2] - 2026-11-12

### Changed

- Bumped the iOS native pins to Tapp `1.1.24` and Tapp-Adjust `1.1.27` for Swift Package Manager and CocoaPods. Tapp-Networking remains at `1.1.7`, and Adjust remains at `5.0.1`.
- These native versions include the stale-keychain affiliate configuration fix from Tapp-iOS: the affiliate/environment configuration is re-saved correctly, which unblocks Adjust startup on iOS.

## [0.1.0-alpha.1]

### Changed

- First release published from GitHub Actions via npm trusted publishing with provenance (no npm token). There are no code changes relative to `0.1.0-alpha.0`.

## [0.1.0-alpha.0]

### Added

- Initial release of the `tapp-adjust-capacitor-sdk` Capacitor plugin, a superset of `tapp-capacitor-sdk`: every core method, event, type, and error semantic is unchanged.
- Core TypeScript API: `start`, `url`, `handleTappEvent`, `shouldProcess`, `fetchLinkData`, `fetchOriginLinkData`, and the events `deferredLinkReceived` and `didFailResolvingURL` (retained until the first listener attaches). `start` selects the Adjust affiliate natively; there is no affiliate option and no Adjust app token in JavaScript.
- Adjust API on iOS and Android: `handleEvent`, `getAdjustAttribution`, `adjustGetAdid`, `adjustGetIdfa`, `adjustTrackAdRevenue`, `adjustSetPushToken`, `adjustGdprForgetMe`, `adjustTrackThirdPartySharing`, `adjustTrackMeasurementConsent`, `adjustEnable`, `adjustDisable`, `adjustIsEnabled`, `adjustSwitchToOfflineMode`, `adjustSwitchBackToOnlineMode`, `adjustAddGlobalCallbackParameter`, `adjustAddGlobalPartnerParameter`, `adjustRemoveGlobalCallbackParameter`, `adjustRemoveGlobalPartnerParameter`, `adjustRemoveGlobalCallbackParameters`, `adjustRemoveGlobalPartnerParameters`, and `adjustGetSdkVersion`.
- iOS-only Adjust API: `adjustVerifyAppStorePurchase`, `adjustTrackAppStoreSubscription` (price, currency, and transactionId only), `adjustConvert`, `adjustRequestAppTrackingAuthorization`, `adjustAppTrackingAuthorizationStatus` (a promise), and `adjustUpdateSkanConversionValue`.
- Android-only Adjust API: `adjustTrackPlayStoreSubscription`, `adjustVerifyPlayStorePurchase`, `adjustVerifyAndTrackPlayStorePurchase`, `adjustGetGoogleAdId`, `adjustGetAmazonAdId`, `adjustGetGooglePlayInstallReferrer` (typed subset: `installReferrer`, `referrerClickTimestampSeconds`, `installBeginTimestampSeconds`), and `adjustSetReferrer`.
- Result types `AdjustAttribution`, `AdjustInstallReferrer`, and `VerifyResult`, and one options type per method. Optional result fields are omitted when the native SDK returns no value.
- Error handling: every Adjust method and `handleEvent` rejects `NOT_STARTED` before `start()`; a method the platform does not implement (and every method on web) rejects `UNIMPLEMENTED` instead of staying pending; invalid input rejects `INVALID_ARGUMENT`. Further codes: `INVALID_URL` (`adjustConvert`), `SKAN_ERROR`, `INSTALL_REFERRER_ERROR`, `HANDLE_EVENT_ERROR`, and `UNAVAILABLE`.
- Global callback and partner parameters map `{ key, value }` to each platform's native argument order (iOS takes the value first).
- `adjustVerifyPlayStorePurchase` maps `transactionId` (the Play purchase token) and `productId` to the native purchase object in the correct order.
- Android lifecycle: `adjustOnResume` and `adjustOnPause` are forwarded natively from the plugin's resume and pause callbacks after a successful `start()`, including one call for an Activity that is already resumed when `start()` finishes. `handleOnNewIntent` is not hooked. There are no public `adjustOnResume` or `adjustOnPause` methods.
- iOS Swift bridge (`CAPBridgedPlugin`), distributed through Swift Package Manager and CocoaPods. The Android Kotlin bridge uses the package `so.tapp.capacitor.adjust`. Both register the plugin under the JavaScript name `Tapp`.
- Pinned native SDK versions:
  - iOS `Tapp` `1.1.23`
  - iOS `Tapp-Adjust` `1.1.26`
  - iOS `Tapp-Networking` `1.1.7`
  - iOS Adjust `ios_sdk` `5.0.1` (direct Swift Package Manager `exact` pin; CocoaPods `Adjust` `= 5.0.1`)
  - iOS Adjust `adjust_signature_sdk` `3.47.0` (direct Swift Package Manager `exact` pin; within `ios_sdk` 5.0.1's `3.18.0..<4.0.0` range, matching Android)
  - Android `com.github.tapp-so.Tapp-Android:Tapp-Adjust` `1.1.6` (transitive: `Tapp-Core` `1.1.6`, `adjust-android` and `adjust-android-webbridge` `5.0.0`, `adjust-android-signature` `strictly 3.47.0`, `installreferrer` `2.2`)
- Requirements: iOS 15.0, Android minSdk 24, Capacitor 6, 7, and 8 (peer `@capacitor/core` `>=6.0.0 <9.0.0`).
  - Capacitor 6 and 7 apps must raise their iOS deployment target and Android `minSdkVersion` to the minimums above.
- Mutual exclusion with `tapp-capacitor-sdk`: on Android, the build fails with `Install exactly one of tapp-capacitor-sdk or tapp-adjust-capacitor-sdk.` when both plugins are installed. iOS has no compile-time guard, and co-installing is unsupported.
- Plugin privacy manifest (`PrivacyInfo.xcprivacy`) covering Tapp SDK data only: Device ID, Product Interaction, and Other Data Types, none linked to the user or used for tracking. The bundled Adjust iOS SDK 5.0.1 ships its own manifest that declares tracking (`NSPrivacyTracking` true, eight `consent.adjust.*` tracking domains, and a linked Device ID used for tracking); Xcode merges it into the app's privacy report. See the README Privacy section.
- `publishConfig` with dist tag `alpha` and npm provenance. `npm pack` builds `dist` through the `prepack` script (replacing `prepublishOnly`).
- npm releases use the manual Publish workflow (`workflow_dispatch`, main only, `npm-publish` environment) with npm trusted publishing and no token; the first version is published manually (see RELEASING.md).
- Web stub: validates `start` input, reports that Tapp is not supported on web, and rejects with `INVALID_ARGUMENT`, `INVALID_URL`, and `UNIMPLEMENTED`.
- Shared URL validation for `shouldProcess` and `fetchLinkData` on web, iOS, and Android: the URL is trimmed and must be an absolute URL with a scheme. `javascript:`, `data:`, and `file:` are rejected (case-insensitive) with `INVALID_URL`.
- Example app (`example-app/`) with the core demo and an Adjust section, including iOS-only and Android-only blocks that show "unsupported on this platform" for `UNIMPLEMENTED`, plus a JitPack sync hook.
- CI: JavaScript checks, Android unit tests and release build, Android host builds for Capacitor 6, 7, and 8, an iOS test and build job, a JS/types check against the Capacitor peer range, and an `exclusive-install` job that installs both plugins and expects the Android build to fail with the guard message.

### Known limitations

- Link handling is JavaScript-side only. With the Adjust affiliate, `shouldProcess` is `true` for URLs that have an `adj_t` parameter, which differs from the core plugin.
- The web platform is not supported.
- On 2026-11-12 the plugin was tested on a physical iPhone 13 Pro Max: it started and returned attribution and the Adjust device ID. The SKAN update (`adjustUpdateSkanConversionValue`) timed out because the example app does not include StoreKit. Link handling was not tested with this plugin on a device (the core-plugin link tests do not cover it), and Android was only tested on an emulator.
- Still unverified on a device: deferred links, Universal Links and App Links, cold and warm start, Adjust session tracking and the Android first-resume forwarding, ATT, purchase verification, and SKAN (the attempt timed out).
- The iOS bridge has been built with Xcode (2026-11-12, importing `Tapp`, `TappNetworking`, and `TappAdjust` together) and ran on a physical iPhone 13 Pro Max, where `adjustGetSdkVersion` returned `ios5.0.1`. It was originally written on a Linux machine without the iOS SDK, where the Swift files were only syntax-parsed and the mapping unit tests ran on Linux. The Capacitor Swift Package Manager builds and the Capacitor iOS example simulator build are recorded as passed on 2026-11-12.
- Android native callbacks may never fire: in `Tapp-Adjust`, `runAdjustCall` swallows local exceptions and skips the callback, and the adapter returns without a callback when no Adjust service is resolved. This is native behavior; the plugin adds no timeout. The Adjust SDK itself might also not invoke a callback in some conditions on either platform; this has not been observed or tested.
- With CocoaPods, the `AdjustSignature` pod is not pinned by this plugin and floats within `~> 3.18`. A CocoaPods build has not been run.
- `adjust-android-signature` is pinned `strictly 3.47.0` on Android, which can conflict with host apps that depend on another version.
- Manifest entries contributed by the Adjust AARs on Android have not been inspected, and a minified release build with Adjust has not been tested.
