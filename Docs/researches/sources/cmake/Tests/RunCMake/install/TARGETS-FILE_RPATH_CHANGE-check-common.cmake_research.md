# Research: sources/cmake/Tests/RunCMake/install/TARGETS-FILE_RPATH_CHANGE-check-common.cmake

## Purpose
This script is a post-action verifier for the `TARGETS-FILE_RPATH_CHANGE-check-common` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake install-command coverage for target installation rules, component selection, RPATH handling, optional artifacts, and helper install scripts/fixtures.

## Important APIs/Data Structures
Primary commands: `file()`, `set()`, `string()`, `macro()`, `if()`, `message()`, `return()`, `else()`. Notable variables/properties: `RunCMake_TEST_BINARY_DIR`, `RunCMake_TEST_FAILED`, `CMAKE_SYSTEM_NAME`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `file()` -> `set()` -> `string()` -> `set()` -> `macro()` -> `if()` -> `message()` -> `string()`. It also contains conditional branches via `if()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are `cmake_install.cmake`. At the suite level it depends on the `install` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Within the listed install fixtures, naming ties this file to install-case scripts, check scripts, and expected-output oracles that share the same case prefix. Textual references from other listed files include `TARGETS-FILE_RPATH_CHANGE-new_rpath-check.cmake`, `TARGETS-FILE_RPATH_CHANGE-old_rpath-check.cmake`.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct; binary-format and platform differences can make path-rewrite expectations brittle.

## Test/Build Signals
## Test/build signals
signal strength comes mainly from companion-case naming and location within the suite.
