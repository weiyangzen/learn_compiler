# Research: sources/cmake/Source/CTest/cmCTestRunScriptCommand.h

## Purpose
This header declares the CTest script command that runs nested scripts from within script mode.

## Important APIs/Data Structures
- `cmCTestRunScriptCommand` inherits `cmCTestCommand`.
- The sole override is `InitialPass`, matching the standard CMake command interface.

## Control Flow
- The class exists only as a command adapter: parse raw command arguments at script-evaluation time and delegate execution.

## Dependencies
- Depends on the `cmCTestCommand` base and `cmExecutionStatus`.
- Construction and `CTest` access come from the inherited command infrastructure.

## Integration Points
- Installed by `cmCTestScriptHandler::CreateCMake` as `ctest_run_script`.
- Provides the script-facing entry point to `cmCTestScriptHandler::RunScript`.

## Risks
- Since the contract is intentionally tiny, any future feature growth has to fit the raw-argument command pattern.

## Test/Build Signals
- This small wrapper is well suited to script-mode smoke tests verifying that nested script invocation is wired correctly.
