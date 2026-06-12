# Research: sources/cmake/Source/cmInstallAndroidMKExportGenerator.h

## Purpose
Declares the Android.mk specialization of the install export generator hierarchy.

## Important APIs/Data Structures
- Inherits from `cmInstallExportGenerator`.
- Overrides `InstallSubcommand()` to return `"EXPORT_ANDROID_MK"`.
- Constructor accepts export set, destination, file permissions, configuration list, component metadata, file name, namespace, and diagnostic context.

## Control Flow
The header establishes that Android.mk export installs reuse the generic export-install flow but identify themselves with a distinct subcommand string.

## Dependencies
Depends on the base class `cmInstallExportGenerator` and forward declarations for `cmDiagnosticContext` and `cmExportSet`.

## Integration Points
Consumed by `cmInstallCommand.cxx` when the `EXPORT_ANDROID_MK` install subcommand is parsed.

## Risks
The interface is thin; most risk is inherited from the base export generator contract and backend-specific generator implementation.

## Test/Build Signals
Compile-time compatibility is the main signal. Functional testing belongs to install/export scenarios that specifically request Android.mk output.
