# Research: sources/cmake/Tests/RunCMake/include/CMP0024-NEW.cmake

## Purpose
- This script tests `include()` behavior, usually around policy changes, malformed include targets, variable propagation, or module/package lookup semantics.
- The file is part of a matrix that distinguishes OLD, WARN, and NEW policy outcomes using tightly scoped examples.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `enable_language()`, `add_library()`, `add_subdirectory()`.
- Notable variables or symbolic tokens present in the file: `CXX`, `SHARED`.

## Control Flow
- The script is mostly declarative and relies on command evaluation order from top to bottom.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/include/CMP0024-NEW-result.txt`, `sources/cmake/Tests/RunCMake/include/CMP0024-NEW-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/include` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Include-behavior tests are sensitive to policy transitions and to differences between script mode, project mode, and subdirectory evaluation contexts.

## Test/Build Signals
- This artifact contributes to `RunCMake/include` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `enable_language()`, `add_library()`, `add_subdirectory()` indicates whether the file contributes at configure time, script time, or post-build verification time.
