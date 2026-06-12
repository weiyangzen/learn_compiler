# Research: sources/cmake/Source/cmInstallCMakeConfigExportGenerator.h

## Purpose
Declares the main install export generator for CMake package config files.

## Important APIs/Data Structures
- Inherits from `cmInstallExportGenerator`.
- Overrides `InstallSubcommand()` with `"EXPORT"`.
- Declares an override of `GenerateScript`.
- Stores two immutable mode flags: `ExportOld` and `ExportPackageDependencies`.

## Control Flow
The header shows that the class mostly inherits generic export behavior but intercepts script generation to influence the concrete export backend before common processing runs.

## Dependencies
Depends on the base class and forward declarations for `cmDiagnosticContext` and `cmExportSet`.

## Integration Points
Instantiated by the install command parser for the `EXPORT` signature.

## Risks
The presence of extra mode flags means parser and backend must stay in sync about feature meaning and defaults.

## Test/Build Signals
Compile-time signal comes from constructor compatibility. Runtime signal comes from export-file content tests across legacy and dependency-export modes.
