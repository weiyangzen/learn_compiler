# Research: sources/cmake/Source/CTest/cmCTestUpdateCommand.h

## Purpose
Declares the `ctest_update` command wrapper that plugs update behavior into the generic CTest handler-command framework.

## Important APIs/Data Structures
- `UpdateArguments` extends the base command argument set with `Source`, `ReturnValue`, `VersionOverride`, `VersionOnly`, and `Quiet`.
- `ExecuteUpdate` is the private implementation entry point, while `InitialPass` is the script-command hook invoked by the interpreter.
- `GetName` fixes the script-visible command name to `ctest_update`.

## Control Flow
- The surrounding framework parses a `ctest_update(...)` invocation, fills `UpdateArguments`, and dispatches into `ExecuteUpdate`.
- Actual VCS detection and XML generation live in the paired `.cxx` file; this header defines the stable interface contract.

## Dependencies
- Depends on `cmCTestHandlerCommand` and the execution-status forward declaration.

## Integration Points
- Integrated into the CTest script-command registry as the command object representing update steps in dashboard scripts.

## Risks
- Any change to argument shape here changes script-language compatibility and must stay synchronized with parser bindings in the implementation.

## Test/Build Signals
- Test/build signal is mostly behavioral: successful parsing of `ctest_update(...)` arguments and dispatch into the update implementation.
