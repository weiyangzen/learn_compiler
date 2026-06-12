# Research: sources/cmake/Tests/RunCMake/message/RunCMakeTest.cmake

## Purpose
This is the suite harness for `message`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for `message()` severity, log-level filtering, indentation, context, and configure-log output.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake_script()`, `run_cmake()`, `set()`, `run_cmake_command()`, `unset()`, `foreach()`, `endforeach()`. Notable variables/properties: `RunCMake`, `RunCMake_TEST_COMMAND_WORKING_DIRECTORY`, `CMAKE_COMMAND`, `RunCMake_SOURCE_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `run_cmake_script()` -> `run_cmake()` -> `set()` -> `run_cmake_command()` -> `unset()` -> `run_cmake()` -> `foreach()`. It also iterates with `foreach()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`, `warnmessage-rootdir.cmake`, `message-all-loglevels.cmake`, `message-indent.cmake`, `message-indent-multiline.cmake`, `message-context.cmake`, `message-checks.cmake`. At the suite level it depends on the `message` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
