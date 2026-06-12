# Research: sources/cmake/Source/cmExportInstallFileGenerator.cxx

## Purpose
Implements common install-tree export behavior for multiple output formats. It computes installed locations, rewrites install prefixes into relocatable expressions, validates exported interface paths, and manages per-configuration companion files.

## Important APIs/data structures
- Core location/file APIs: `GenerateImportFileConfig`, `SetImportLocationProperty`, `PopulateImportProperties`, `GetImportXcFrameworkLocation`.
- Export-topology helpers: `CollectExports`, `FindExportInfo`, `HandleMissingTarget`, and duplicate/missing-target diagnostics.
- Install-context property helpers: `PopulateInterfaceProperties`, file-set interface population, include/link/source path validation, and `CheckInterfaceDirs`.
- State fields track generated per-config import files and C++ module side files.

## Control flow
- Rewrites install-interface generator expressions through `ReplaceInstallPrefix()`.
- Emits one sidecar import file per enabled configuration.
- Builds installed `IMPORTED_LOCATION`, `IMPORTED_IMPLIB`, or `IMPORTED_OBJECTS` properties depending on artifact type.
- Validates interface paths to prevent relative paths, build-tree leakage, source-tree leakage, or unsupported context-sensitive expressions in installed exports.
- Resolves missing linked targets to uniquely namespaced peers or emits fatal diagnostics for ambiguous exports.

## Dependencies
- Depends on `cmInstallExportGenerator`, `cmInstallTargetGenerator`, `cmTargetExport`, `cmGeneratorFileSet`, `cmGeneratorExpression`, and `cmGeneratedFileStream`.

## Integration points
- Shared install-tree backend for CMake-config, Android.mk, package-info, and SBOM exporters.
- Feeds generated file paths back to installers through `ConfigImportFiles`, `ConfigCxxModuleFiles`, and `ConfigCxxModuleTargetFiles`.

## Risks
- Path validation is intentionally strict and can reject exports that appear to work locally but are not relocatable.
- Object-library and bundle/framework handling are platform-sensitive and easy to miss in tests.
- The export-topology checks assume consistent namespace/export-set uniqueness across the whole project.

## Test/build signals
- Installed-path validation, relocatable prefix rewriting, and per-config side-file generation are high-value regression targets.
- Diagnostics for duplicate targets, missing targets, relative paths, and source/build-tree leakage are explicit and testable.
