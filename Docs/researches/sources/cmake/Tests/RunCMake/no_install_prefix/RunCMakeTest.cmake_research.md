# Research: sources/cmake/Tests/RunCMake/no_install_prefix/RunCMakeTest.cmake

## Purpose
This is the suite harness for `no_install_prefix`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for projects that omit or provide `CMAKE_INSTALL_PREFIX` and the resulting diagnostics.

## Important APIs/Data Structures
Primary commands: `include()`, `set()`, `file()`, `run_cmake()`, `list()`. Notable variables/properties: `RunCMake`, `RunCMake_TEST_OPTIONS`, `RunCMake_BINARY_DIR`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `set()` -> `file()` -> `set()` -> `run_cmake()` -> `file()` -> `list()` -> `run_cmake()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`, `prefix/NoPrefix/NoPrefixConfig.cmake`. At the suite level it depends on the `no_install_prefix` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
