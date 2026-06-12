# Research: sources/cmake/Tests/RunCMake/install/TARGETS-FILE_RPATH_CHANGE-old_rpath-check.cmake

## Purpose
This script is a post-action verifier for the `TARGETS-FILE_RPATH_CHANGE-old_rpath-check` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `include()`, `skip_without_rpath_change_rule()`, `string()`, `set()`, `check()`, `if()`, `endif()`. Notable variables/properties: `RunCMake_SOURCE_DIR`, `TARGETS`, `RunCMake_BINARY_DIR_regex`, `RunCMake_BINARY_DIR`, `CMAKE_SHARED_LIBRARY_RPATH_ORIGIN_TOKEN`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `include()` -> `skip_without_rpath_change_rule()` -> `string()` -> `set()` -> `string()` -> `check()` -> `if()` -> `set()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are `${RunCMake_SOURCE_DIR}/TARGETS-FILE_RPATH_CHANGE-check-common.cmake`, `TARGETS-FILE_RPATH_CHANGE-check-common.cmake`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `TARGETS-FILE_RPATH_CHANGE-old_rpath.cmake`. Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; binary-format and platform differences can make path-rewrite expectations brittle.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
