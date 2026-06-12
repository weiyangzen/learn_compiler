# Research: sources/cmake/Tests/RunCMake/option/RunCMakeTest.cmake

## Purpose
This is the suite harness for `option`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for `option()` behavior around policy `CMP0077` and second-pass cache interactions.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake()`. Notable variables/properties: `RunCMake`, `CMP0077`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `run_cmake()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`. At the suite level it depends on the `option` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
