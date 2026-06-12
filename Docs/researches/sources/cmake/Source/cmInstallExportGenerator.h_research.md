# Research: sources/cmake/Source/cmInstallExportGenerator.h

## Purpose
Declares the common base class for install generators that create and then install export files.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Key accessors expose the export set, namespace, main import file, destination, destination file, file name, temp dir, C++ module directory, and local generator.
- `InstallSubcommand()` is pure virtual and differentiates concrete install signatures.
- Holds `ExportSet`, `FilePermissions`, `FileName`, `Namespace`, `CxxModulesDirectory`, `TempDir`, `MainImportFile`, `LocalGenerator`, and backend pointer `EFGen`.

## Control Flow
The header establishes a compute phase plus overridden script-generation hooks. Concrete subclasses supply the install subcommand identity and optionally tweak generation before the common export-install flow runs.

## Dependencies
Depends on `cmInstallGenerator`, `std::unique_ptr`, and forward declarations for export-related types.

## Integration Points
Base class for `cmInstallAndroidMKExportGenerator`, `cmInstallCMakeConfigExportGenerator`, and `cmInstallPackageInfoExportGenerator`.

## Risks
This class concentrates shared state across several export modes, so member or hook changes affect all export install flows. Backend ownership through `EFGen` also makes type discipline important.

## Test/Build Signals
Compile-time signal comes from inheritance and virtual-override stability. Functional validation should cover each concrete subclass because they all reuse this shared machinery.
