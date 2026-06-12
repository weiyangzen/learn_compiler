# Research: sources/cmake/Source/cmExportAndroidMKGenerator.cxx

## Purpose
Implements the common Android NDK `Android.mk` export logic shared by build-tree and install-tree exporters. It translates exported target usage requirements into NDK prebuilt-library variables.

## Important APIs/data structures
- `GenerateImportFile()` wraps header emission and main-body generation.
- `GenerateInterfaceProperties()` maps CMake interface properties into `LOCAL_*` Android.mk assignments.
- `GetImportPrefixWithSlash()` returns `$(_IMPORT_PREFIX)/` for install-style path rewriting.

## Control flow
- Writes the import header only when not appending.
- Delegates target enumeration and `LOCAL_MODULE`/`LOCAL_SRC_FILES` setup to subclass `GenerateMainFile()` and `GenerateImportTargetCode()`.
- During property emission, dispatches on property names to populate `LOCAL_CPP_FEATURES`, `LOCAL_SHARED_LIBRARIES`, `LOCAL_STATIC_LIBRARIES`, `LOCAL_EXPORT_LDLIBS`, `LOCAL_EXPORT_C_INCLUDES`, and `LOCAL_EXPORT_LDFLAGS`.
- Chooses `PREBUILT_SHARED_LIBRARY` or `PREBUILT_STATIC_LIBRARY` include lines based on target type.

## Dependencies
- Depends on `cmGeneratorTarget`, `cmLinkItem`, `cmList`, `cmStringAlgorithms`, and `cmSystemTools`.
- Inherits common export-property harvesting from `cmExportFileGenerator`.

## Integration points
- Base class for `cmExportBuildAndroidMKGenerator` and `cmExportInstallAndroidMKGenerator`.
- Consumes interface properties prepared by the generic export pipeline and re-encodes them for the NDK build system.

## Risks
- Translation is lossy: many properties become comments or are ignored for unsupported target kinds.
- The implementation assumes one relevant configuration when looking up link interfaces and link implementations.
- Raw linker-flag handling mixes full paths, `-l` flags, and relative install paths, which is easy to regress.

## Test/build signals
- Output is deterministic text generation, making golden-file tests practical.
- The explicit property-name branching highlights which interface properties Android export tests should cover.
