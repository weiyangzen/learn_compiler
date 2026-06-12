# Research: sources/cmake/Tests/RunCMake/set_property/RunCMakeTest.cmake

## Purpose
This is the suite harness for `set_property`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake()`, `set()`, `run_cmake_command()`. Notable variables/properties: `RunCMake`, `IMPORTED_GLOBAL`, `TEST`, `USER_PROP`, `USER_PROP_INHERITED`, `RunCMake_TEST_BINARY_DIR`, `RunCMake_BINARY_DIR`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `run_cmake()` -> `set()` -> `run_cmake()` -> `set()` -> `run_cmake_command()` -> `run_cmake()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
