# Research: sources/cmake/Source/cmExportBuildAndroidMKGenerator.h

## Purpose
Declares the build-tree Android.mk exporter used by the `export()` command.

## Important APIs/data structures
- Inherits from `cmExportBuildFileGenerator` and `cmExportAndroidMKGenerator`.
- Adds `SetAppendMode(bool)` for reuse of an existing output file.
- Overrides `GenerateMainFile`, `GenerateImportHeaderCode`, and `GenerateImportTargetCode`.

## Control flow
- The header defines the specialization boundary: build-tree target discovery comes from `cmExportBuildFileGenerator`, while Android.mk formatting comes from `cmExportAndroidMKGenerator`.
- `GetGenerateType()` hard-codes `BUILD`, which changes some base-class property translation behavior.

## Dependencies
- Includes both build-tree and Android.mk base headers plus `cmStateTypes`.

## Integration points
- Instantiated by `cmExportCommand` for `ANDROID_MK` build exports.
- Shares the common export file path, namespace, configuration list, and target-selection mechanisms of the generic build exporter.

## Risks
- Multiple inheritance and virtual inheritance require the implementation to preserve constructor ordering and override correctness.
- `GetCxxModulesDirectory()` returns empty, confirming that this format ignores C++ module side files.

## Test/build signals
- Append mode and Android.mk emission are the main behavioral axes to exercise.
- Since the header declares no extra data members, most runtime behavior lives in inherited state and the `.cxx` overrides.
