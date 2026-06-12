# Research: sources/cmake/Source/CTest/cmCTestReadCustomFilesCommand.cxx

## Purpose
This command implementation exposes `ctest_read_custom_files(...)` inside CTest script mode. It is a thin wrapper around `cmCTest::ReadCustomConfigurationFileTree`.

## Important APIs/Data Structures
- Single entry point: `cmCTestReadCustomFilesCommand::InitialPass`.
- Uses `cmExecutionStatus` to access the current `cmMakefile`.
- Delegates real work to `this->CTest->ReadCustomConfigurationFileTree(arg, &mf)`.

## Control Flow
- Rejects an empty argument list with a script error.
- Retrieves the active makefile from `cmExecutionStatus`.
- Iterates each argument path and asks `cmCTest` to read custom configuration files rooted there.
- Returns `true` unless argument validation fails.

## Dependencies
- Depends directly on `cmCTest`, `cmExecutionStatus`, and the inherited `cmCTestCommand` base behavior.
- No internal parsing or filesystem logic lives here; all semantics are deferred to `cmCTest`.

## Integration Points
- Registered by `cmCTestScriptHandler::CreateCMake` as the implementation behind the `ctest_read_custom_files` script command.
- Lets script authors inject extra `CTestCustom.cmake` trees before later dashboard phases.

## Risks
- Error handling is minimal. If `ReadCustomConfigurationFileTree` reports issues only through logging, the command still returns success.
- Semantics depend entirely on `cmCTest` internals, so this wrapper is stable only if that API contract remains unchanged.

## Test/Build Signals
- The only direct failure signal is the incorrect-argument-count error.
- Multi-argument iteration is a visible script-level behavior worth regression coverage.
