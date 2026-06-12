# Research: sources/cmake/Source/cmInstallPackageInfoExportGenerator.cxx

## Purpose
Implements the package-info export install generator by attaching the generic export-install base class to the package-info backend and derived package metadata arguments.

## Important APIs/Data Structures
- Constructor forwards destination, permissions, configurations, component, C++ module directory, and metadata from `cmPackageInfoArguments`.
- `EFGen` is set to `cmExportInstallPackageInfoGenerator`.

## Control Flow
Construction derives the package file name and namespace from `cmPackageInfoArguments`, initializes the common export-install base with them, and then creates the package-info backend generator. The destructor is defaulted.

## Dependencies
Depends on `cmInstallExportGenerator`, `cmExportInstallPackageInfoGenerator`, `cmExportInstallFileGenerator`, `cmPackageInfoArguments`, `cmDiagnosticContext`, and `cmExportSet`.

## Integration Points
Used by both direct `install(PACKAGE_INFO ...)` handling and mapped package-info export paths originating from standard export sets.

## Risks
This wrapper assumes package metadata validation already happened in the parser layer. Any divergence between `cmPackageInfoArguments` naming and backend expectations would surface here indirectly.

## Test/Build Signals
Runtime signal should come from package-info export generation tests, especially around derived file names and namespaces.
