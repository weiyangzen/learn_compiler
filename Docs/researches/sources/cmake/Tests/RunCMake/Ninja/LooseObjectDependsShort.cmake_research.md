# Research: sources/cmake/Tests/RunCMake/Ninja/LooseObjectDependsShort.cmake

## Purpose
This file defines the `LooseObjectDependsShort` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise loose object depends short, usually by emitting generator state that sibling check or output fixtures validate. The case body is 27 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `enable_language`, `add_custom_command`, `add_custom_target`, `add_library`, `add_dependencies`, `target_include_directories`, `target_link_libraries`.
- Declared build objects: targets `dep`, `top`, `create-command.h`, `create-target.h`; outputs `"${CMAKE_CURRENT_BINARY_DIR}/command.h"`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `enable_language` -> `add_custom_command` -> `add_custom_target` -> `add_library` -> `add_dependencies` -> `target_include_directories` -> `target_link_libraries`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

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
- Configured targets: `dep`, `top`, `create-command.h`, `create-target.h`.
- Generated outputs named in the script: `"${CMAKE_CURRENT_BINARY_DIR}/command.h"`.
