# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean.cmake

## Purpose
This file defines the `Clean` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise clean, usually by emitting generator state that sibling check or output fixtures validate. The case body is 17 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_executable`, `set_target_properties`, `add_library`, `include`, `generate_output_files`.
- Declared build objects: targets `exeall`, `exenotall`, `mylib`, `myobj`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_executable` -> `set_target_properties` -> `add_library` -> `include` -> `generate_output_files`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-notall-ninja-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `exeall`, `exenotall`, `mylib`, `myobj`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean-release-notall-ninja-check.cmake`.
