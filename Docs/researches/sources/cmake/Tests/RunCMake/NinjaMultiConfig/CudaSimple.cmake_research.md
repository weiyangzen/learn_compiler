# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple.cmake

## Purpose
This file defines the `CudaSimple` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise cuda simple, usually by emitting generator state that sibling check or output fixtures validate. The case body is 25 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `cmake_policy`, `enable_language`, `file`, `add_library`, `set_target_properties`, `target_link_libraries`, `add_executable`, `if`, `set`, `endif`.
- Declared build objects: targets `simplecudaexe`, `simplecudaobj`, `simplecudashared`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Important state variables: `generate_output_files_NO_EXE_LIB`.

## Control Flow
The case configures its behavior through the top-level sequence `cmake_policy` -> `enable_language` -> `file` -> `add_library` -> `set_target_properties` -> `target_link_libraries` -> `add_executable` -> `if`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple-all-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple-debug-target-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Simple.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `simplecudaexe`, `simplecudaobj`, `simplecudashared`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple-all-clean-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple-debug-target-build-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Simple.cmake`.
