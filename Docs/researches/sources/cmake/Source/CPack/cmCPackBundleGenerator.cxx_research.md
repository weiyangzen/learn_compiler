# Research: sources/cmake/Source/CPack/cmCPackBundleGenerator.cxx

## Purpose
Implements macOS application-bundle packaging on top of the drag-and-drop generator, including optional code signing.

## Important APIs/Data Structures
- `InitializeInternal()` validates `CPACK_BUNDLE_NAME` and resolves `codesign` if signing is requested.
- `GetPackagingInstallPrefix()` redirects staged install content into `<Bundle>.app/Contents/Resources`.
- `ConstructBundle()` copies the required plist and icon plus optional startup command into the app bundle skeleton.
- `SignBundle()` signs optional nested files, the main binary, and finally the app bundle.
- `PackageFiles()` sequences bundle construction, signing, and DMG creation.

## Control Flow
Initialization ensures required bundle metadata exists up front. Packaging then constructs the bundle layout under `toplevel`, optionally copies a startup executable into `Contents/MacOS`, performs codesign passes if configured, and finally delegates to `CreateDMG()`.

## Dependencies
Depends on `cmCPackDragNDropGenerator` for DMG creation and base file-copy helpers, plus `cmSystemTools` for program lookup and permissions.

## Integration Points
Consumes `CPACK_BUNDLE_*` options for naming, plist, icon, startup command, signing identity, entitlements, and additional files to sign. Produces a `.app` tree and then a DMG package.

## Risks
This flow is macOS-specific and heavily dependent on correctly provided assets. Code-signing order matters, and user-specified relative signing targets can easily drift from the staged bundle layout.

## Test/Build Signals
Useful tests are bundle-asset validation, startup-command installation, unsigned packaging, and signed packaging with nested files/entitlements. Build-only coverage is weak.
