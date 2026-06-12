# Research: sources/cmake/Source/cmInstallSbomExportGenerator.h

## Purpose
Declares the concrete install-export generator used for SBOM export installs.

## Important APIs/Data Structures
- Inherits from `cmInstallExportGenerator`.
- Constructor accepts `cmExportSet*`, destination, permissions, config list, component/message flags, `cmSbomArguments`, modules directory, and diagnostic context.
- `InstallSubcommand() const override` returns `"SBOM"`, which identifies the install subcommand family to shared base logic.
- Copy operations are deleted to preserve single-owner generator state.

## Control Flow
The header defines a construction-only customization point: instantiate, then let inherited export-generator flow drive generation. No extra public behavior is added beyond the SBOM identity string.

## Dependencies
Depends on `cmInstallExportGenerator.h` and forward-declares `cmDiagnosticContext`, `cmExportSet`, and `cmSbomArguments`.

## Integration Points
The type is selected by higher-level install command parsing when the SBOM export path is requested. It integrates with export-set processing through the base class and the constructor's `cmExportSet*`.

## Risks
Most semantics are inherited, so the main risk is assuming this class adds behavior beyond choosing the SBOM-specific export-file generator and subcommand label.

## Test/Build Signals
Tests should confirm the type is instantiated for SBOM installs, reports `"SBOM"`, and preserves the base export-generator contract.
