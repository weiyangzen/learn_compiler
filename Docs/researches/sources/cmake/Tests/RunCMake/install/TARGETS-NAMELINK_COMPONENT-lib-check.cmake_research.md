# Research: sources/cmake/Tests/RunCMake/install/TARGETS-NAMELINK_COMPONENT-lib-check.cmake

## Purpose
This script is a post-action verifier for the `TARGETS-NAMELINK_COMPONENT-lib-check` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `if()`, `set()`, `elseif()`, `else()`, `endif()`, `check_installed()`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `if()` -> `set()` -> `elseif()` -> `set()` -> `elseif()` -> `set()` -> `elseif()` -> `set()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-NAMELINK_COMPONENT-all-check.cmake`, `TARGETS-NAMELINK_COMPONENT-dev-check.cmake`, `TARGETS-NAMELINK_COMPONENT-uns-check.cmake`, `TARGETS-NAMELINK_COMPONENT.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
post-action verification in `TARGETS-NAMELINK_COMPONENT-all-check.cmake`, `TARGETS-NAMELINK_COMPONENT-dev-check.cmake`, `TARGETS-NAMELINK_COMPONENT-uns-check.cmake`.
