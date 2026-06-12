# Research: sources/cmake/Tests/RunCMake/Ninja/SubDir.cmake

## Purpose
This file defines the `SubDir` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise sub dir, usually by emitting generator state that sibling check or output fixtures validate. The case body is 8 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `include`, `add_subdirectory`, `add_custom_target`, `add_test`, `install`, `message`.
- Declared build objects: targets `TopFail`.
- Included modules/scripts: `CTest`.

## Control Flow
The case configures its behavior through the top-level sequence `include` -> `add_subdirectory` -> `add_custom_target` -> `add_test` -> `install` -> `message`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `CTest`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/Ninja/SubDir-build-stdout.txt`, `sources/cmake/Tests/RunCMake/Ninja/SubDir-install-stdout.txt`, `sources/cmake/Tests/RunCMake/Ninja/SubDir-test-stdout.txt`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `TopFail`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/Ninja/SubDir-build-stdout.txt`, `sources/cmake/Tests/RunCMake/Ninja/SubDir-install-stdout.txt`, `sources/cmake/Tests/RunCMake/Ninja/SubDir-test-stdout.txt`.
