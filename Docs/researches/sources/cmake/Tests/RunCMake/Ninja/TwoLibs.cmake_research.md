# Research: sources/cmake/Tests/RunCMake/Ninja/TwoLibs.cmake

## Purpose
This file defines the `TwoLibs` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise two libs, usually by emitting generator state that sibling check or output fixtures validate. The case body is 16 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `set`, `add_library`, `include_directories`, `add_executable`, `target_link_libraries`, `include`.
- Declared build objects: targets `hello`, `greeting`, `greeting2`.
- Included modules/scripts: `CheckOutput.cmake`, `CheckNoPrefixSubDir.cmake`.
- Important state variables: `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `HELLO_OUTPUT_STRING`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `set` -> `add_library` -> `include_directories` -> `add_executable` -> `target_link_libraries` -> `include`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `CheckOutput.cmake`, `CheckNoPrefixSubDir.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/greeting.c`, `sources/cmake/Tests/RunCMake/Ninja/greeting2.c`, `sources/cmake/Tests/RunCMake/Ninja/hello_with_two_greetings.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/greeting.c`, `sources/cmake/Tests/RunCMake/Ninja/greeting2.c`, `sources/cmake/Tests/RunCMake/Ninja/hello_with_two_greetings.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
- Configured targets: `hello`, `greeting`, `greeting2`.
