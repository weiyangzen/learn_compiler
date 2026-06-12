# Research: sources/cmake/Source/cmInstallPackageInfoExportGenerator.h

## Purpose
Declares the package-info specialization of the install export generator hierarchy.

## Important APIs/Data Structures
- Inherits from `cmInstallExportGenerator`.
- Overrides `InstallSubcommand()` with `"PACKAGE_INFO"`.
- Constructor accepts export set, destination, file permissions, configurations, component, exclusion flag, `cmPackageInfoArguments`, C++ module directory, and diagnostic context.

## Control Flow
The header shows this class as a thin specialization that relies on inherited export-install behavior once constructed.

## Dependencies
Depends on `cmInstallExportGenerator` and forward declarations for `cmDiagnosticContext`, `cmExportSet`, and `cmPackageInfoArguments`.

## Integration Points
Instantiated by install command package-info paths and potentially by export-to-package-info mapping logic.

## Risks
The interface couples package metadata and export install generation tightly, so changes in package-info argument semantics can force constructor churn.

## Test/Build Signals
Compile-time signal is limited. Functional tests should verify package-info-specific backend output while reusing generic export-install mechanics.
