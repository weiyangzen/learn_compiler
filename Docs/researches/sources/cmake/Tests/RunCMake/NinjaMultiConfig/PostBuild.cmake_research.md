# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostBuild.cmake

## Purpose
This file defines the `PostBuild` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise post build, usually by emitting generator state that sibling check or output fixtures validate. The case body is 6 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `add_executable`, `add_custom_command`.
- Declared build objects: targets `Exe`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `add_executable` -> `add_custom_command`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostBuild-debug-in-release-graph-build-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostBuild-release-build-stdout.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaMultiConfig/main.c`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Configured targets: `Exe`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostBuild-debug-in-release-graph-build-stdout.txt`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/PostBuild-release-build-stdout.txt`.
