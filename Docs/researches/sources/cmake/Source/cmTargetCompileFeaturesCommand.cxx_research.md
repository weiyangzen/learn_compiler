# Research: sources/cmake/Source/cmTargetCompileFeaturesCommand.cxx

## Purpose
Implements `target_compile_features(...)`, translating scoped feature names into target-required language feature state.

## Important APIs/Data Structures
Defines `TargetCompileFeaturesImpl`, derived from `cmTargetPropCommandBase`. The direct-content path uses `cmStandardLevelResolver` and its `AddRequiredTargetFeature` API instead of appending raw strings directly to the target.

## Control Flow
After the base parser resolves target and scopes, `HandleDirectContent` iterates the requested features. Each feature is validated and applied through `cmStandardLevelResolver`; on failure it captures the generated error and aborts the command. Interface content is still written as `INTERFACE_COMPILE_FEATURES` via the base class.

## Dependencies
Depends on `cmStandardLevelResolver`, `cmTargetPropCommandBase`, `cmList`, `cmMakefile`, and message helpers.

## Integration Points
Bridges user-facing feature requests to the language-standard resolver, which can set or validate related target state such as standard levels and compile-feature requirements.

## Risks
Unlike simpler property commands, success depends on resolver logic outside this file. Feature naming, compiler support tables, and policy behavior can change outcomes even when parsing succeeds.

## Test/Build Signals
Tests should cover valid feature application, invalid feature rejection, and interaction between direct and interface scopes. Build success requires the resolver API to remain stable.
