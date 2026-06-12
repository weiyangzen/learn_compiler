# Research: sources/cmake/Tests/RunCMake/set_property/Common.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `set_property` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for `set_property()` and related property scopes such as SOURCE_FILE, TEST, FILE_SET, IMPORTED_GLOBAL, and custom properties.

## Important APIs/Data Structures
Primary commands: `enable_language()`, `macro()`, `add_custom_target()`, `set_property()`, `get_property()`, `message()`, `endmacro()`, `add_library()`. Notable variables/properties: `TARGET`, `FILE_SET`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `enable_language()` -> `macro()` -> `add_custom_target()` -> `set_property()` -> `get_property()` -> `message()` -> `set_property()` -> `endmacro()`. It also defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are `foo.c`. At the suite level it depends on the `set_property` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `COMPILE_DEFINITIONS.cmake`, `COMPILE_FEATURES.cmake`, `COMPILE_OPTIONS.cmake`, `INCLUDE_DIRECTORIES.cmake`, `LINK_DIRECTORIES.cmake`, `LINK_LIBRARIES.cmake`, `LINK_OPTIONS.cmake`, `SOURCES.cmake`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
