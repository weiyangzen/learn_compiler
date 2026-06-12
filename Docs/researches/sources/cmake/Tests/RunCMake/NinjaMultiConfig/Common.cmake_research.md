# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/Common.cmake

## Purpose
This file defines the `Common` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise common, usually by emitting generator state that sibling check or output fixtures validate. The case body is 62 lines.

## Important APIs/Data Structures
- Defined helpers: function `generate_output_files`.
- Dominant CMake commands: `function`, `set`, `foreach`, `get_property`, `if`, `else`, `endif`, `string`, `endforeach`, `file`.
- Declared build objects: outputs `"${CMAKE_BINARY_DIR}/target_files_$<CONFIG>.cmake"`.
- Important state variables: `content`, `file`, `filename`, `linker_file`, `linker_filename`, `soname_file`, `soname_filename`, `exe_file`, `exe_filename`, `exe_lib_file`.

## Control Flow
The case configures its behavior through the top-level sequence `function` -> `set` -> `foreach` -> `get_property` -> `if` -> `else` -> `endif` -> `string`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Clean.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CudaSimple.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandGenerator.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/CustomCommandsAndTargets.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/ExcludeFromAll.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Framework.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/FrameworkDependencyAutogen.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/Install.cmake`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Generated outputs named in the script: `"${CMAKE_BINARY_DIR}/target_files_$<CONFIG>.cmake"`.
