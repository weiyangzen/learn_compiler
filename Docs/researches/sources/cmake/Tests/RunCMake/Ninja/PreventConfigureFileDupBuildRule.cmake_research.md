# Research: sources/cmake/Tests/RunCMake/Ninja/PreventConfigureFileDupBuildRule.cmake

## Purpose
This file defines the `PreventConfigureFileDupBuildRule` CMake test case in the `Ninja` suite. It configures a minimal project or target graph intended to exercise prevent configure file dup build rule, usually by emitting generator state that sibling check or output fixtures validate. The case body is 4 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `enable_language`, `configure_file`, `add_subdirectory`.

## Control Flow
The case configures its behavior through the top-level sequence `enable_language` -> `configure_file` -> `add_subdirectory`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/Ninja/PreventTargetAliasesDupBuildRule.cmake`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Explicit references from other listed files come from `sources/cmake/Tests/RunCMake/Ninja/SubDirConfigureFileDup/CMakeLists.txt`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/Ninja/PreventTargetAliasesDupBuildRule.cmake`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/Ninja/RunCMakeTest.cmake`.
