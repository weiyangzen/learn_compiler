# Research: sources/cmake/Source/cmExportInstallAndroidMKGenerator.h

## Purpose
Declares the install-tree Android.mk exporter used by `install(EXPORT_ANDROID_MK ...)`.

## Important APIs/data structures
- Inherits from `cmExportAndroidMKGenerator` and `cmExportInstallFileGenerator`.
- Constructor takes `cmInstallExportGenerator*`.
- Overrides duplicate-target reporting, main-file generation, header/target emission, and missing-target complaint formatting for namespace vectors.

## Control flow
- `GetGenerateType()` fixes the Android base behavior to `INSTALL`.
- `GenerateImportTargetsConfig()` explicitly forwards to the Android base no-op implementation because Android exports do not use the normal config-script model.

## Dependencies
- Depends on install-export infrastructure plus Android.mk formatting support.

## Integration points
- Ties install export-set semantics to Android.mk output.
- Uses `GetConfigFileNameSeparator()` even though per-config files are effectively bypassed for this format.

## Risks
- Multiple inheritance plus the custom duplicate/missing-target wording make this class sensitive to behavior drift in both parent hierarchies.
- Empty C++ module directory again signals no module-side-file support.

## Test/build signals
- Tests should focus on install-path prefixing, duplicate-target diagnostics, and correct omission of unsupported target kinds.
