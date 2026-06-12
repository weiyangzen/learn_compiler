# Research: sources/cmake/Tests/RunCMake/return/RunCMakeTest.cmake

## Purpose
This is the suite harness for `return`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for the `return()` command, propagation semantics, and policy `CMP0140`.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake()`. Notable variables/properties: `RunCMake`, `CMP0140`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `run_cmake()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
