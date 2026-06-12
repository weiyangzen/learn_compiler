# Research: sources/cmake/Tests/RunCMake/project/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `project` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for `project()` semantics, language activation, version metadata, policy handling, and code-injection hooks.

## Important APIs/Data Structures
Primary commands: `if()`, `else()`, `cmake_minimum_required()`, `cmake_policy()`, `elseif()`, `endif()`, `project()`, `include()`. Notable variables/properties: `RunCMake_TEST`, `CMP0180`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `if()` -> `else()` -> `cmake_minimum_required()` -> `if()` -> `cmake_policy()` -> `elseif()` -> `cmake_policy()` -> `endif()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are `${RunCMake_TEST}.cmake`. At the suite level it depends on the `project` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
