# Research: sources/cmake/Tests/RunCMake/include/ParentVariableScript.cmake

## Purpose
- This script tests `include()` behavior, usually around policy changes, malformed include targets, variable propagation, or module/package lookup semantics.
- The file is part of a matrix that distinguishes OLD, WARN, and NEW policy outcomes using tightly scoped examples.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `if()`, `message()`, `endif()`, `include()`.
- Notable variables or symbolic tokens present in the file: `DEFINED`, `CMAKE_PARENT_LIST_FILE`, `SEND_ERROR`, `STATUS`, `CMAKE_CURRENT_LIST_DIR`.

## Control Flow
- Control flow is driven by `if()` branches; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/include/ParentVariableScript`, `sources/cmake/Tests/RunCMake/include/ParentVariableScript-stdout.txt`.

## Integration Points
- The main integration point is the `RunCMake/include` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Include-behavior tests are sensitive to policy transitions and to differences between script mode, project mode, and subdirectory evaluation contexts.

## Test/Build Signals
- This artifact contributes to `RunCMake/include` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include SEND_ERROR: `CMAKE_PARENT_LIST_FILE` is not expected to be set here; STATUS: ParentVariableScript.cmake: '${CMAKE_PARENT_LIST_FILE}', showing that the script encodes its own pass/fail conditions.
- Command usage such as `if()`, `message()`, `endif()`, `include()` indicates whether the file contributes at configure time, script time, or post-build verification time.
