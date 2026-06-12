# Research: sources/cmake/Tests/RunCMake/OBJECT_NAME/ShortInstallStrategy.cmake

## Purpose
This file defines the `ShortInstallStrategy` CMake test case in the `OBJECT_NAME` suite. It configures a minimal project or target graph intended to exercise short install strategy, usually by emitting generator state that sibling check or output fixtures validate. The case body is 6 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `add_library`, `set_property`, `install`.
- Declared build objects: targets `objlib`.
- Important state variables: `CMAKE_INSTALL_OBJECT_NAME_STRATEGY`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `add_library` -> `set_property` -> `install`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/OBJECT_NAME/Consume-ShortInstallStrategy.cmake`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/ShortInstallStrategy-build-check.cmake`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/ShortInstallStrategy-install-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/OBJECT_NAME/lib.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/OBJECT_NAME/RunCMakeTest.cmake`.
- Configured targets: `objlib`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/OBJECT_NAME/Consume-ShortInstallStrategy.cmake`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/ShortInstallStrategy-build-check.cmake`, `sources/cmake/Tests/RunCMake/OBJECT_NAME/ShortInstallStrategy-install-check.cmake`.
