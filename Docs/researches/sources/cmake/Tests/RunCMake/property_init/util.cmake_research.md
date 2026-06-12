# Research: sources/cmake/Tests/RunCMake/property_init/util.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `property_init` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for initial target-property values across target kinds and artifact-producing commands.

## Important APIs/Data Structures
Primary commands: `set()`, `function()`, `list()`, `endfunction()`, `prepare_properties()`, `get_property()`, `if()`, `else()`. Notable variables/properties: `CMAKE_CONFIGURATION_TYPES`, `CMAKE_BUILD_TYPE`, `TARGET`, `CMAKE_COMMAND`, `CMAKE_EXECUTABLE`, `CMAKE_`, `RunCMake_TEST`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `set()` -> `function()` -> `set()` -> `list()` -> `set()` -> `endfunction()` -> `function()` -> `prepare_properties()`. It also contains conditional branches via `if()`, iterates with `foreach()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are minimal or absent. At the suite level it depends on the `property_init` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
It lives beside a listed `RunCMakeTest.cmake`, which is the suite-level entry point for sibling cases. Textual references from other listed files include `CMakeLists.txt`.

## Risks
Key risks: diagnostic wording changes can invalidate stderr/stdout baselines even when behavior is otherwise correct.

## Test/Build Signals
## Test/build signals
suite-level orchestration exists in the listed `RunCMakeTest.cmake`.
