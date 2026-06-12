# Research: sources/cmake/Source/cmEnableTestingCommand.cxx

## Purpose
Implements the `enable_testing()` command by marking testing as enabled in the current makefile scope.

## Important APIs/Data Structures
- Entry point `cmEnableTestingCommand(...)`.
- Side effect: `status.GetMakefile().AddDefinition("CMAKE_TESTING_ENABLED", "1")`.

## Control Flow
The command ignores its argument vector and unconditionally sets the `CMAKE_TESTING_ENABLED` definition before returning success.

## Dependencies
Depends on `cmExecutionStatus` and `cmMakefile`.

## Integration Points
This command is the switch that downstream test-generation code can consult to know whether testing support should be active for the current directory tree.

## Risks
The implementation is intentionally minimal, so any future need for argument validation or policy checks would require changing behavior. Since the effect is a plain definition write, callers must rely on broader conventions to place the command at the project root when needed.

## Test/Build Signals
Relevant tests should confirm the variable is set and that downstream testfile generation honors it.
