# Research: sources/cmake/Tests/RunCMake/project/RunCMakeTest.cmake

## Purpose
This is the suite harness for `project`. It includes the shared `RunCMake` driver and enumerates the individual cases that should be configured, executed, or script-run. Within the listed files, it is the dispatcher that turns case names into runnable tests. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `include()`, `run_cmake_with_options()`, `if()`, `run_cmake()`, `endif()`, `set()`, `unset()`. Notable variables/properties: `RunCMake`, `CMAKE_CURRENT_LIST_DIR`, `RunCMake_DEFAULT_stderr`, `RunCMake_GENERATOR`, `CMP0048`, `CMP0096`, `CMP0180`, `RunCMake_TEST_NO_CLEAN`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `run_cmake_with_options()` -> `if()` -> `run_cmake()` -> `endif()` -> `run_cmake()` -> `set()` -> `run_cmake()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are `RunCMake`, `CodeInjection/initial_cache_1.cmake`, `CodeInjection/initial_cache_2.cmake`, `CodeInjection/initial_cache_3.cmake`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Integration is loose: the file mainly participates by being present at the expected path and by matching the naming conventions of neighboring fixtures.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
