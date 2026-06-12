# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/ExternalProject.cmake

## Purpose
This file defines the `ExternalProject` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise external project, usually by emitting generator state that sibling check or output fixtures validate. The case body is 9 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `include`, `ExternalProject_Add`.
- Included modules/scripts: `ExternalProject`.

## Control Flow
The case configures its behavior through the top-level sequence `include` -> `ExternalProject_Add`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `ExternalProject`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
