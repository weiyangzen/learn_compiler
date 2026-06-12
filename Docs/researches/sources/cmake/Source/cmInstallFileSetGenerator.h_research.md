# Research: sources/cmake/Source/cmInstallFileSetGenerator.h

## Purpose
Declares the install generator responsible for target file-set installation.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Public queries expose `GetDestination`, `GetOptional`, `GetFileSetName`, `GetFileSet`, and `GetTarget`.
- `DestinationContext` reports both resolved destination text and whether condition evaluation was context-sensitive.
- Private state holds `TargetName`, `LocalGenerator`, `FileSet`, `FileSetName`, `FilePermissions`, `Optional`, and `Target`.

## Control Flow
The header indicates a compute step that resolves target/file-set metadata and a per-config emission step that installs resolved file lists.

## Dependencies
Depends on `cmInstallGenerator` and forward declarations for file-set, target, export, and local-generator types.

## Integration Points
Used by target-install parsing and friended to `cmExportInstallCMakeConfigGenerator`, which suggests export-file generation may inspect its internals.

## Risks
The friend relationship means changes here can affect export generation beyond direct install script emission. The nullable `FileSet` state also implies no-op behavior is a first-class outcome.

## Test/Build Signals
Compile-time signal is moderate because several subsystems reference the type. Functional tests should ensure destination helpers and no-op private file-set behavior remain stable.
