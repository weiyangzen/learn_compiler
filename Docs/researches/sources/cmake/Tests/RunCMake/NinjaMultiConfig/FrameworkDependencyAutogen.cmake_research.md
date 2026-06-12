# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/FrameworkDependencyAutogen.cmake

## Purpose
This file defines the `FrameworkDependencyAutogen` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise framework dependency autogen, usually by emitting generator state that sibling check or output fixtures validate. The case body is 20 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `set`, `file`, `add_library`, `target_link_libraries`, `set_target_properties`, `include`, `generate_output_files`.
- Declared build objects: targets `test1`, `test2`.
- Included modules/scripts: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Important state variables: `CMAKE_LINK_DEPENDS_NO_SHARED`, `QT_VERSION_MAJOR`, `fake_moc_path`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `set` -> `file` -> `add_library` -> `target_link_libraries` -> `set_target_properties` -> `include` -> `generate_output_files`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `${CMAKE_CURRENT_LIST_DIR}/Common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/empty.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/empty.c`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/simplelib.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `test1`, `test2`.
