# Research: sources/cmake/Tests/RunCMake/project/LanguagesDuplicate-check.cmake

## Purpose
This script is a post-action verifier for the `LanguagesDuplicate-check` case family. Its job is to inspect generated install/build state and assert that the case produced the expected filesystem layout, properties, or diagnostics. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `if()`, `set()`, `endif()`, `string()`. Notable variables/properties: `RunCMake_TEST_FAILED`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `if()` -> `set()` -> `endif()` -> `if()` -> `string()` -> `endif()` -> `string()` -> `endif()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
Closest companion files in the same case family are `LanguagesDuplicate.cmake`. It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
