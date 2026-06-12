# Research: sources/cmake/Tests/RunCMake/Ninja/CustomCommandTargetComments.cmake

## Purpose
This file defines the `CustomCommandTargetComments` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise custom command target comments, usually by emitting generator state that sibling check or output fixtures validate. The case body is 12 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_executable`, `add_custom_command`.
- Declared build objects: targets `hello`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_executable` -> `add_custom_command`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/hello.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/hello.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `hello`.
