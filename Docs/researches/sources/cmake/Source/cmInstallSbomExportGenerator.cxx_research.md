# Research: sources/cmake/Source/cmInstallSbomExportGenerator.cxx

## Purpose
Implements the small adapter that turns SBOM install arguments into a concrete export-install generator backed by `cmExportInstallSbomGenerator`.

## Important APIs/Data Structures
- `cmInstallSbomExportGenerator(...)` forwards most install/export parameters to `cmInstallExportGenerator`.
- The constructor initializes `EFGen` with `cm::make_unique<cmExportInstallSbomGenerator>(this, args)`.
- The destructor is defaulted, so lifecycle ownership is intentionally handled by base-class fields and smart pointers.

## Control Flow
Construction is the whole behavior. The base constructor receives destination, permissions, configurations, component/message flags, package filename, namespace, modules directory, and diagnostic context. After that, the file swaps in the SBOM-specific export-file generator implementation.

## Dependencies
It depends on `cmInstallSbomExportGenerator.h`, `cmInstallExportGenerator`, `cmExportInstallSbomGenerator`, `cmExportInstallFileGenerator`, `cmSbomArguments`, and `cmDiagnosticContext`.

## Integration Points
This file is the bridge between parsed `install(SBOM ...)` state and the export-file generation subsystem. The important integration is the `EFGen` polymorphic hook used by the base export install generator.

## Risks
The file contains no validation of `cmSbomArguments`; correctness depends on upstream parsing. Any mismatch between base-class expectations and `cmExportInstallSbomGenerator` behavior would surface at generation time, not here.

## Test/Build Signals
Build signals are minimal: successful construction should produce an SBOM-flavored export generator and report the `"SBOM"` subcommand through the header-defined override.
