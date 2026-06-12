# Research: sources/cmake/Tests/RunCMake/set_property/CMakeLists.txt

## Purpose
This file defines a concrete CMake project fixture used by the `set_property` RunCMake coverage. It supplies the minimum project structure needed for the surrounding case scripts to exercise behavior under realistic configure/build conditions. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `cmake_minimum_required()`, `project()`, `include()`. Notable variables/properties: `RunCMake_TEST`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `cmake_minimum_required()` -> `project()` -> `include()`.

## Dependencies
Directly referenced dependencies from the file content are `${RunCMake_TEST}.cmake`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `CMP0180-NEW.cmake`, `CMP0180-OLD.cmake`, `CMP0180.cmake`.

## Risks
Key risks: the main risk is silent coupling to suite naming conventions and harness assumptions rather than internal logic complexity.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
