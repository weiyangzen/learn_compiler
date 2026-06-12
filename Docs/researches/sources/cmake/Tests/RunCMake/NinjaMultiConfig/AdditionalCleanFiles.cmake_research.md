# Research: sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles.cmake

## Purpose
This file defines the `AdditionalCleanFiles` CMake test case in the `NinjaMultiConfig` suite. It configures a minimal project or target graph intended to exercise additional clean files, usually by emitting generator state that sibling check or output fixtures validate. The case body is 3 lines.

## Important APIs/Data Structures
- Dominant CMake commands: `file`, `set_directory_properties`.
- Declared build objects: outputs `$<CONFIG>.txt`.

## Control Flow
The case configures its behavior through the top-level sequence `file` -> `set_directory_properties`. When the harness loads this file, those commands materialize a tiny target graph, file-generation rule, or property assignment whose generated build files become the real subject of the test.

## Dependencies
- Nearest harness file: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.

## Integration Points
- It plugs into `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`, which is the nearest suite driver or project entry point.
- Related same-directory fixtures/cases: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-all-clean-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-release-clean-build-check.cmake`.

## Risks
- Because the case is intentionally minimal, it may only cover the narrow path encoded here. Related behaviors can regress elsewhere if they do not produce the same generated-file shape or target graph.
- Configuration-dependent generator expressions make the case especially sensitive to single-config versus multi-config semantics and file naming.

## Test/Build Signals
- Nearest harness: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/RunCMakeTest.cmake`.
- Generated outputs named in the script: `$<CONFIG>.txt`.
- Paired artifacts available in the same directory: `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-all-clean-ninja-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-check.cmake`, `sources/cmake/Tests/RunCMake/NinjaMultiConfig/AdditionalCleanFiles-release-clean-build-check.cmake`.
