# Research: sources/cmake/Source/cmExportInstallAndroidMKGenerator.cxx

## Purpose
Implements install-tree Android.mk export generation for `install(EXPORT_ANDROID_MK ...)`.

## Important APIs/data structures
- `GenerateMainFile()` collects install export targets and emits Android.mk records.
- `GenerateImportHeaderCode()` computes `_IMPORT_PREFIX` relative to the installed export location and caches per-target destination metadata in a temporary `__dest` property.
- `GenerateImportTargetCode()` writes the prebuilt-library module and installed source path.

## Control flow
- Collects target exports from the install export set, skipping duplicates through inherited logic.
- Emits Android.mk target definitions, gathers install-interface properties, and rewrites interface link libraries for install context.
- Header generation computes how many `..` path segments are needed from the export file destination back to the install prefix.

## Dependencies
- Depends on `cmExportInstallFileGenerator` for export-set traversal and install-context property harvesting.
- Uses `cmInstallExportGenerator`, `cmInstallTargetGenerator`, `cmGeneratorTarget`, and `cmTargetExport`.

## Integration points
- Concrete install-tree counterpart to `cmExportBuildAndroidMKGenerator`.
- Works with `cmExportAndroidMKGenerator` for common Android.mk property formatting.

## Risks
- Writing `__dest` onto target properties is a localized hack; it couples header generation and target emission through mutable target state.
- Like the build-tree Android.mk exporter, it assumes a single representative configuration when selecting target filenames.

## Test/build signals
- Relative `_IMPORT_PREFIX` computation and destination-property caching are the most fragile behavior points.
- Android install export tests should verify correct paths for library/archive destinations and interface-library omission.
