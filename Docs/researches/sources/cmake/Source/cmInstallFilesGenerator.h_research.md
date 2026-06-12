# Research: sources/cmake/Source/cmInstallFilesGenerator.h

## Purpose
Declares the install generator used for installing individual files or programs.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Public methods expose `Compute`, `GetDestination`, `GetRename`, `GetFiles`, and `GetOptional`.
- Protected emission hooks are `GenerateScriptActions`, `GenerateScriptForConfig`, and `AddFilesInstallRule`.
- Stores `Files`, `FilePermissions`, `Rename`, `Programs`, `Optional`, and `LocalGenerator`.

## Control Flow
The header defines the common generator lifecycle: resolve local context, compute config-sensitive values, and emit install rules through overridden hooks.

## Dependencies
Depends on `cmInstallGenerator` and forward declarations for `cmDiagnosticContext` and `cmLocalGenerator`.

## Integration Points
Serves as a foundational generator class reused by several install command entry points.

## Risks
Because the same class handles both regular files and programs, callers must set `Programs` correctly or the generated `file(INSTALL TYPE ...)` rule changes semantics.

## Test/Build Signals
Compile-time signal is straightforward. Runtime coverage should validate both file and program modes plus rename/configuration interactions.
