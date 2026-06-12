# Research: sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSObject.cmake

## Purpose
This file defines the `LinkObjRHSObject` CMake test case in the `ObjectLibrary` suite. It configures a minimal project or target graph intended to exercise link obj rhsobject, usually by emitting generator state that sibling check or output fixtures validate. The case body is 10 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_library`, `target_compile_definitions`, `target_link_libraries`, `add_executable`.
- Declared build objects: targets `exe`, `AnObjLib`, `AnotherObjLib`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_library` -> `target_compile_definitions` -> `target_link_libraries` -> `add_executable`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSObject-build-result.txt`, `sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSObject-build-stdout.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/ObjectLibrary/a.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/b.c`, `sources/cmake/Tests/RunCMake/ObjectLibrary/exe.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/ObjectLibrary/RunCMakeTest.cmake`.
- Configured targets: `exe`, `AnObjLib`, `AnotherObjLib`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSObject-build-result.txt`, `sources/cmake/Tests/RunCMake/ObjectLibrary/LinkObjRHSObject-build-stdout.txt`.
