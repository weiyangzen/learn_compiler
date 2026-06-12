# Research: sources/cmake/Tests/RunCMake/Ninja/CustomCommandExplicitDepends.cmake

## Purpose
This file defines the `CustomCommandExplicitDepends` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise custom command explicit depends, usually by emitting generator state that sibling check or output fixtures validate. The case body is 36 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `cmake_minimum_required`, `project`, `add_custom_command`, `set`, `add_library`, `target_link_libraries`.
- Declared build objects: targets `dep`, `top`; outputs `"${CMAKE_CURRENT_BINARY_DIR}/command-option.h"`, `"${CMAKE_CURRENT_BINARY_DIR}/command-variable-on.h"`, `"${CMAKE_CURRENT_BINARY_DIR}/command-variable-off.h"`.
- Important state variables: `CMAKE_ADD_CUSTOM_COMMAND_DEPENDS_EXPLICIT_ONLY`.

## Control Flow
The case configures its behavior through the top-level sequence `cmake_minimum_required` -> `project` -> `add_custom_command` -> `set` -> `add_library` -> `target_link_libraries`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/dep.c`, `sources/cmake/Tests/RunCMake/Ninja/top.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/dep.c`, `sources/cmake/Tests/RunCMake/Ninja/top.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `dep`, `top`.
- Generated outputs named in the script: `"${CMAKE_CURRENT_BINARY_DIR}/command-option.h"`, `"${CMAKE_CURRENT_BINARY_DIR}/command-variable-on.h"`, `"${CMAKE_CURRENT_BINARY_DIR}/command-variable-off.h"`.
