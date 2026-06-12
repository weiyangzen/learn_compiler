# Research: sources/cmake/Source/cmInstallImportedRuntimeArtifactsGenerator.h

## Purpose
Declares the install generator for imported runtime artifacts.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Public API exposes `Compute`, `GetTarget`, `GetOptional`, and `GetDestination`.
- Private state stores `TargetName`, resolved `Target`, `FilePermissions`, and `Optional`.

## Control Flow
The header indicates a compute phase that resolves an imported target and a per-config generation phase that emits install rules based on resolved artifact paths.

## Dependencies
Depends on `cmDiagnosticContext`, `cmInstallGenerator`, and a forward declaration of `cmGeneratorTarget`.

## Integration Points
Used both directly by imported-runtime-artifact install commands and indirectly by runtime dependency set items.

## Risks
The generator assumes imported-target semantics, so misuse with normal targets would be conceptually wrong even if target lookup succeeded.

## Test/Build Signals
Compile-time signal is straightforward. Runtime coverage should ensure target resolution and destination evaluation behave correctly across configurations.
