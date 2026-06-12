# Research: sources/cmake/Tests/RunCMake/property_init/CompileSources.cmake

## Purpose
This CMake script defines a single RunCMake test case or helper fixture for the `property_init` suite. It sets up the command invocation, target graph, policy state, or expected failure mode needed to probe one narrow behavior. RunCMake coverage for initial target-property values across target kinds and artifact-producing commands.

## Important APIs/Data Structures
Primary commands: `set()`, `if()`, `list()`, `endif()`, `macro()`, `endmacro()`, `cmake_language()`, `add_language_properties()`. Notable variables/properties: `CMAKE_CURRENT_BINARY_DIR`, `CMAKE_HOST_APPLE`, `CMAKE_GENERATOR`, `CMAKE_Cc_std_11_STANDARD_COMPILE_OPTION`.

## Control Flow
The top-level flow is mostly declarative and proceeds in command order: `set()` -> `if()` -> `list()` -> `endif()` -> `macro()` -> `list()` -> `endmacro()` -> `set()`. It also contains conditional branches via `if()`, defines helper callable blocks.

## Dependencies
Directly referenced dependencies from the file content are `_i.h`, `_ispc.h`. At the suite level it depends on the `property_init` RunCMake fixture conventions captured by the listed companion files.

## Integration Points
The listed suite harness invokes this case via `run_cmake(CompileSources)` semantics.

## Risks
Key risks: platform or policy branches can hide regressions on generators not covered by the active branch; binary-format and platform differences can make path-rewrite expectations brittle.

## Test/Build Signals
## Test/build signals
suite entry wired through `run_cmake` in `RunCMakeTest.cmake`.
