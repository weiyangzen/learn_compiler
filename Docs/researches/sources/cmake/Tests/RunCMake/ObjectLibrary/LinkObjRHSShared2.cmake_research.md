# Research: sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSShared2.cmake

## Purpose
This file defines the `LinkObjRHSShared2` CMake test case in the `ObjectLibrary` suite. It configures a minimal project or target graph intended to exercise link obj rhsshared2, usually by emitting generator state that sibling check or output fixtures validate. The case body is 14 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_definitions`, `add_library`, `target_compile_definitions`, `set_target_properties`, `target_link_libraries`, `add_executable`.
- Declared build objects: targets `exe`, `AnObjLib`, `A`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_definitions` -> `add_library` -> `target_compile_definitions` -> `set_target_properties` -> `target_link_libraries` -> `add_executable`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.
- Configured targets: `exe`, `AnObjLib`, `A`.
