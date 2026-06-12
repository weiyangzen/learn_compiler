# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostfixAndLocation.cmake

## Purpose
This file defines the `PostfixAndLocation` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise postfix and location, usually by emitting generator state that sibling check or output fixtures validate. The case body is 20 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `set`, `enable_language`, `add_library`, `include`, `generate_output_files`.
- Declared build objects: targets `mylib`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Important state variables: `CMAKE_INTERMEDIATE_DIR_STRATEGY`, `CMAKE_DEBUG_POSTFIX`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY_DEBUG`, `CMAKE_LIBRARY_OUTPUT_DIRECTORY_RELEASE`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY_DEBUG`, `CMAKE_RUNTIME_OUTPUT_DIRECTORY_RELEASE`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY`, `CMAKE_ARCHIVE_OUTPUT_DIRECTORY_DEBUG`.

## Control Flow
The case configures its behavior through the top-level sequence `set` -> `enable_language` -> `add_library` -> `include` -> `generate_output_files`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostfixAndLocation-debug-in-release-graph-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostfixAndLocation-release-in-release-graph-build-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `mylib`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostfixAndLocation-debug-in-release-graph-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostfixAndLocation-release-in-release-graph-build-check.cmake`.
