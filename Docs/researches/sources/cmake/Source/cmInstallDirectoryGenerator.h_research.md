# Research: sources/cmake/Source/cmInstallDirectoryGenerator.h

## Purpose
Declares the install generator used for directory-copy installation rules.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Public methods: `Compute`, `GetDestination`, `GetDirectories`, and `GetOptional`.
- Protected hooks: `GenerateScriptActions`, `GenerateScriptForConfig`, and `AddDirectoryInstallRule`.
- Stores `Directories`, `FilePermissions`, `DirPermissions`, `LiteralArguments`, `Optional`, and `LocalGenerator`.

## Control Flow
The header exposes a pattern common in the install subsystem: compute local context, resolve destination/directories, then emit either shared or config-specific script actions.

## Dependencies
Depends on `cmInstallGenerator` and forward declarations for `cmDiagnosticContext` and `cmLocalGenerator`.

## Integration Points
Built by the `DIRECTORY` install subcommand and consumed later when the global install script is generated.

## Risks
The presence of both file and directory permissions plus literal arguments means parser and generator must stay aligned on which values are valid and how they map into `file(INSTALL)` syntax.

## Test/Build Signals
Compile-time signal is stable. Runtime validation should cover permission propagation and generator-expression-sensitive directory lists.
