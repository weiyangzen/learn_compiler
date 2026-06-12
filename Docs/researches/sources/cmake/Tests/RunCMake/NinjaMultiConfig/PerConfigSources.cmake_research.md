# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/PerConfigSources.cmake

## Purpose
This file defines the `PerConfigSources` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise per config sources, usually by emitting generator state that sibling check or output fixtures validate. The case body is 8 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `file`, `add_executable`.
- Declared build objects: targets `exe`; outputs `"${CMAKE_BINARY_DIR}/main_$<CONFIG>.c"`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `file` -> `add_executable`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `exe`.
- Generated outputs named in the script: `"${CMAKE_BINARY_DIR}/main_$<CONFIG>.c"`.
