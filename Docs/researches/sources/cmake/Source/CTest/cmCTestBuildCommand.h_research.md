# Research: sources/cmake/Source/CTest/cmCTestBuildCommand.h

## Purpose
Declares the `ctest_build` script command adapter that bridges parsed script arguments into a concrete build handler.

## Important APIs/Data Structures
- Inherits from `cmCTestHandlerCommand`.
- Nested `BuildArguments` extends `HandlerArguments` with `NumberErrors`, `NumberWarnings`, `Target`, `Configuration`, `Flags`, `ProjectName`, `ParallelLevel`, `Preset`, and `PresetsFile`.
- Overrides `GetName()`, `InitializeHandler(...)`, `ProcessAdditionalValues(...)`, and `InitialPass(...)`.

## Control Flow
The header shows the standard handler-command pattern used across CTest script commands: parse arguments, initialize a handler, run it through the inherited framework, and then post-process handler results back into script variables.

## Dependencies
- `cmCTestHandlerCommand` and, transitively, `cmCTestCommand`.
- `cmCTestGenericHandler`, `cmExecutionStatus`, and string support.

## Integration Points
- Registered in the CTest script interpreter under the name `ctest_build`.
- `BuildArguments` defines the user-facing script API surface for build-specific options and result variables.

## Risks
- Any changes to argument names or field semantics directly affect script compatibility.
- `ProcessAdditionalValues()` implies a coupling to handlers that can report warning/error totals, so handler substitution would be constrained.

## Test/Build Signals
Validation should cover argument parsing, handler initialization success/failure, and round-tripping of result counts into requested variables. Script-level integration tests are the main signal.
