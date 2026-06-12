# Research: sources/cmake/Tests/RunCMake/project_injected/RunCMakeTest.cmake

## Purpose
This is the suite harness for `project_injected`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for project include injection behavior and the diagnostics produced when injected code runs.

## Important APIs/Data Structures
Primary commands: `include()`, `set()`, `run_cmake()`, `unset()`. Notable variables/properties: `RunCMake`, `RunCMake_TEST_OPTIONS`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `set()` -> `run_cmake()` -> `unset()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`. At the suite level it depends on the `project_injected` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
