# Research: sources/cmake/Tests/RunCMake/return/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `return` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for the `return()` command, propagation semantics, and policy `CMP0140`.

## Important APIs/Data Structures
Primary commands: `cmake_minimum_required()`, `if()`, `endif()`, `project()`, `include()`. Notable variables/properties: `RunCMake_TEST`, `CMP0140`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_minimum_required()` -> `if()` -> `cmake_minimum_required()` -> `endif()` -> `project()` -> `include()`. It also contains conditional branches via `if()`.

## Dependencies
Directly referenced dependencies from the file content are `${RunCMake_TEST}.cmake`. At the suite level it depends on the `return` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
