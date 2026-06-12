# Research: sources/cmake/Source/cmInstallCMakeConfigExportGenerator.cxx

## Purpose
Implements the standard CMake config-file install export generator and adds toggles for legacy link-interface exports and package dependency export behavior.

## Important APIs/Data Structures
- Constructor stores `ExportOld` and `ExportPackageDependencies`.
- `EFGen` is instantiated as `cmExportInstallCMakeConfigGenerator`.
- `GenerateScript` downcasts `EFGen` to the concrete generator to set the two mode flags before deferring to base script generation.

## Control Flow
Construction performs shared export-install setup through `cmInstallExportGenerator`, then selects the CMake-config export backend. During script generation it configures backend booleans and then runs the common export install flow from the base class.

## Dependencies
Depends on `cmInstallExportGenerator`, `cmExportInstallCMakeConfigGenerator`, `cmExportInstallFileGenerator`, `cmDiagnosticContext`, and `cmExportSet`.

## Integration Points
This file is the concrete generator used by `install(EXPORT ...)` after `cmInstallCommand.cxx` validates arguments and resolves export-set metadata.

## Risks
The explicit `static_cast` assumes `EFGen` is always the expected concrete type. Incorrect initialization would turn that into undefined behavior.

## Test/Build Signals
Tests should cover `EXPORT_LINK_INTERFACE_LIBRARIES` and experimental package-dependency export paths to ensure the two toggles actually reach backend emission.
