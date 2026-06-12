# Research: sources/cmake/Source/cmTargetCompileDefinitionsCommand.cxx

## Purpose
Implements `target_compile_definitions(...)` by adapting the shared target-property parser to compile-definition semantics.

## Important APIs/Data Structures
Defines `TargetCompileDefinitionsImpl`, a `cmTargetPropCommandBase` subclass. Its key overrides are `HandleMissingTarget`, `HandleDirectContent`, and `Join`. Direct storage uses `cmTarget::AppendProperty("COMPILE_DEFINITIONS", ...)`.

## Control Flow
The public command function instantiates the implementation and delegates parsing to `HandleArguments`. After the base class resolves scopes, direct content is normalized by stripping a leading `-D` from each item and joining the results with semicolons. Interface content falls back to the base-class behavior, writing `INTERFACE_COMPILE_DEFINITIONS`.

## Dependencies
Depends on `cmTargetPropCommandBase`, `cmTarget`, `cmMakefile`, `cmListFileCache`, and message/string helpers.

## Integration Points
Writes into `cmTarget` usage-requirement storage, which later feeds generator-side compile-definition evaluation.

## Risks
The implementation intentionally rewrites `-DNAME` to `NAME`; any caller relying on literal flag preservation would be surprised. Error reporting for missing targets is user-facing and must stay aligned with other target commands.

## Test/Build Signals
Tests should cover stripping `-D`, mixed scope handling, and missing-target diagnostics. Build success depends on matching the base-class virtual contract.
