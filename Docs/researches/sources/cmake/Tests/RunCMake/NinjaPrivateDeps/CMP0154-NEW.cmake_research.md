# Research: sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW.cmake

## Purpose
This file defines the `CMP0154-NEW` CMake test case in the `NinjaPrivateDeps` suite. It configures a minimal project or target graph intended to exercise cmp0154 new, usually by emitting generator state that sibling check or output fixtures validate. The case body is 2 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `cmake_policy`, `include`.
- Included modules/scripts: `CMP0154-common.cmake`.

## Control Flow
The case configures its behavior through the top-level sequence `cmake_policy` -> `include`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Included scripts/modules: `CMP0154-common.cmake`.
- Local file references in the same test directory: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-common.cmake`.
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-EmptyFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-EmptyFileSet-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-NoFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PrivateFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PrivateFileSet-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PublicFileSet-Source-check.cmake`.
- The script itself reaches into sibling artifacts such as `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-common.cmake`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/RunCMakeTest.cmake`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-EmptyFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-EmptyFileSet-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-NoFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PrivateFileSet-Source-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PrivateFileSet-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaPrivateDeps/CMP0154-NEW-Build-PublicFileSet-Source-check.cmake`.
