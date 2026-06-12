# Research: sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild.cmake

## Purpose
This file defines the `CollisionBuild` CMake test case in the `OBJECT_NAME` suite. It configures a minimal project or target graph intended to exercise collision build, usually by emitting generator state that sibling check or output fixtures validate. The case body is 7 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `add_library`, `set_property`, `add_executable`, `target_link_libraries`.
- Declared build objects: targets `usefuncs`, `objlib`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `add_library` -> `set_property` -> `add_executable` -> `target_link_libraries`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib2.c`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/test.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-result.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-stderr.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-stdout.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-stderr.txt`.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/OBJECT_NAME/Collision.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib2.c`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/test.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Configured targets: `usefuncs`, `objlib`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-result.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-stderr.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-build-stdout.txt`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/CollisionBuild-stderr.txt`.
