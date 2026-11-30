# Migrating to `uxcam-swiftui`

UXCamSwiftUI is distributed only through Swift Package Manager from
`https://github.com/uxcam/uxcam-swiftui`. This guide covers moving to it from:

- the old `uxcam-ios-swiftui` Swift package, and
- the `UXCamSwiftUI` CocoaPods pod ([Migrating from CocoaPods](#migrating-from-cocoapods)).

In both cases the product and imported module remain named `UXCamSwiftUI`, so
application code does not change.

Releases after 3.12.0 require iOS 15.0 or later. Version 3.12.0 is the last one
that supports iOS 13 and 14.

## Migrating from the `uxcam-ios-swiftui` package

The Git package identity changes from `uxcam-ios-swiftui` to `uxcam-swiftui`.

Migrate to 3.11.1 or later. Do not use 3.10.0–3.11.0: App Store Connect rejects
Swift Package Manager apps that ship them (ITMS-90685, ITMS-90206).

### Xcode projects

1. Note every application target currently linked to the `UXCamSwiftUI` product.
2. Remove the `uxcam-ios-swiftui` package dependency.
3. Add `https://github.com/uxcam/uxcam-swiftui`.
4. Select the required UXCamSwiftUI version.
5. Link the `UXCamSwiftUI` product to the same application targets.
6. Resolve package dependencies and commit the updated project and
   `Package.resolved`.
7. Build both a simulator and device destination.

### Package.swift consumers

Replace the dependency URL:

```swift
.package(
    url: "https://github.com/uxcam/uxcam-swiftui",
    from: "3.11.1" // 3.10.0–3.11.0 are rejected by App Store Connect
)
```

Then run `swift package resolve` and commit the updated `Package.resolved`.

### Compatibility

- The old URL remains available permanently for version 1.10.0 and earlier.
- Versions 3.10.0 and later are released from `uxcam-swiftui`.
- Never include both package URLs in one dependency graph. They have different
  package identities but export the same `UXCamSwiftUI` product and module.

## Migrating from CocoaPods

UXCamSwiftUI is no longer published to CocoaPods, and the pod is marked as
deprecated. The last published pod, 3.12.0, still installs and works, but it
will not receive further releases.

### Before you start

- **UXCam must come from one package manager only.** The Swift package brings
  the matching `UXCam` package with it. If `UXCam` also stays in CocoaPods, the
  app links two copies of UXCam (duplicate symbols or duplicate class warnings).
  Remove every direct `pod 'UXCam'` line. If another pod depends on `UXCam`
  (for example a cross-platform plugin), you cannot migrate yet; stay on the
  3.12.0 pod. To check, search `Podfile.lock` for pods that list `UXCam` under
  their dependencies.
- **Check your deployment target.** If your app supports iOS 13 or 14, pin the
  package to exactly `3.12.0` until you raise the target to iOS 15.

### Steps

1. Note every application target that uses the `UXCamSwiftUI` pod.
2. Remove `pod 'UXCamSwiftUI'` and any `pod 'UXCam'` from your `Podfile`.
3. Run `pod install`. If those were your only pods, run `pod deintegrate`
   instead, then delete `Podfile`, `Podfile.lock`, and the `.xcworkspace` that
   CocoaPods generated, and open the `.xcodeproj` from now on.
4. Add `https://github.com/uxcam/uxcam-swiftui` as a package dependency, select
   the version, and link the `UXCamSwiftUI` product to the same application
   targets. If your code also uses `import UXCam` directly, link the `UXCam`
   product to those targets too.
5. Clean the build folder, then build both a simulator and device destination.
6. Commit the updated project and `Package.resolved`.
