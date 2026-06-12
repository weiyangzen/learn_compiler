# Research: sources/cmake/Tests/RunCMake/install/TARGETS-RPATH-all-check.cmake

## Purpose
This script is a post-action verifier for the `TARGETS-RPATH-all-check` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `execute_process()`, `if()`, `set()`, `elseif()`, `endif()`. Notable variables/properties: `CMAKE_INSTALL_PREFIX`, `RunCMake_TEST_FAILED`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `execute_process()` -> `if()` -> `set()` -> `elseif()` -> `set()` -> `elseif()` -> `set()` -> `endif()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-RPATH.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
