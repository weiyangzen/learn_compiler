# Research: sources/cmake/Source/cmExportBuildCMakeConfigGenerator.h

## Purpose
Declares the build-tree generator that writes CMake-native import files.

## Important APIs/data structures
- Inherits from `cmExportCMakeConfigGenerator` and `cmExportBuildFileGenerator`.
- Adds `SetAppendMode(bool)`.
- Overrides `GenerateMainFile`, `GenerateImportTargetsConfig`, file-set directory/file calculators, and C++ module helpers.

## Control flow
- The header shows that this class combines build-tree export discovery with the generic CMake-config text emitter.
- Per-config target information is still emitted through the base `GenerateImportConfig()` path, but the build-tree variant keeps it in the main output rather than separate installed files.

## Dependencies
- Depends on the build exporter and the CMake-config exporter.
- Uses `cmGeneratorTarget`, `cmGeneratorFileSet`, and `cmTargetExport` in override signatures.

## Integration points
- Selected by `cmExportCommand` for non-Android build exports.
- Supplies build-tree-specific file-set and C++ module behavior to the generic CMake-config base class.

## Risks
- The inheritance mix means changes in either base class can alter behavior without interface changes here.
- Empty or unstable C++ module directory configuration directly changes whether auxiliary files are generated.

## Test/build signals
- The override set identifies the main behavior seams: append mode, file sets, config emission, and module side files.
- Header-level compile coverage matters because many virtual signatures must remain aligned with both bases.
