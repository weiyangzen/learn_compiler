# Research: sources/cmake/Tests/RunCMake/load_cache/RunCMakeTest.cmake

## Purpose
This is the suite harness for `load_cache`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for `load_cache()` script and project behavior, including old and new invocation forms.

## Important APIs/Data Structures
Primary commands: `include()`, `file()`, `run_cmake()`, `run_cmake_command()`. Notable variables/properties: `RunCMake`, `RunCMake_BINARY_DIR`, `CMAKE_COMMAND`, `RunCMake_SOURCE_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `file()` -> `run_cmake()` -> `run_cmake_command()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`, `test_project/CMakeCache.txt`, `NewForm_Script.cmake`, `OldForm_Script.cmake`. At the suite level it depends on the `load_cache` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
