# Research: sources/cmake/Source/CTest/cmCTestSleepCommand.cxx

## Purpose
This file implements the simple `ctest_sleep` script command, providing a way for dashboard scripts to pause execution for a specified interval.

## Important APIs/Data Structures
- Single free function: `cmCTestSleepCommand(std::vector<std::string> const&, cmExecutionStatus&)`.
- Uses `cmDuration`, `cmSystemTools::Delay`, and string-to-number conversion helpers.

## Control Flow
- Validates argument count and parses the supported signatures.
- Converts the requested duration into milliseconds and calls `cmSystemTools::Delay`.
- Reports argument errors through `cmExecutionStatus`.

## Dependencies
- Depends on general CMake script-command infrastructure and system timing helpers.
- No state is retained beyond the immediate call.

## Integration Points
- Registered by `cmCTestScriptHandler` as the `ctest_sleep` built-in command.
- Useful in scripts that poll external systems or intentionally space out dashboard stages.

## Risks
- Being a blocking sleep, it pauses the entire script process and any in-process dashboard logic.
- Duration parsing must remain consistent with script documentation or old dashboards may change behavior.

## Test/Build Signals
- Command parsing and error reporting are the main regression surfaces.
- Because time-based tests can be flaky, build tests likely focus on accepted signatures rather than exact sleep duration.
