# Research: sources/cmake/Source/cmInstallCxxModuleBmiGenerator.h

## Purpose
Declares the install generator responsible for C++ module BMI installation.

## Important APIs/Data Structures
- Inherits from `cmInstallGenerator`.
- Exposes `Compute`, `GetDestination`, `GetScriptLocation`, `GetTarget`, `GetFilePermissions`, `GetOptional`, and `GetMessageLevel`.
- Stores `TargetName`, resolved `Target`, `LocalGenerator`, `FilePermissions`, and `Optional`.

## Control Flow
The header indicates a compute phase that resolves a target and a per-configuration script-emission phase handled by `GenerateScriptForConfig`.

## Dependencies
Depends on `cmInstallGenerator` and forward declarations for `cmDiagnosticContext`, `cmGeneratorTarget`, and `cmLocalGenerator`.

## Integration Points
Instantiated by the install command parser when module BMI artifacts need installation rules.

## Risks
The class depends on external generation of helper scripts and on successful target lookup. The public query surface suggests other generators/exporters may inspect its resolved state.

## Test/Build Signals
Compile-time signal is straightforward. Functional coverage should target multi-config generation and missing-target or missing-script scenarios.
