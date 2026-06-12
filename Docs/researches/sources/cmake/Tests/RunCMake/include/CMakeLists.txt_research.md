# Research: sources/cmake/Tests/RunCMake/include/CMakeLists.txt

## Purpose
- This `CMakeLists.txt` file anchors the `RunCMake/include` test directory so CMake can include or execute the listed scenario scripts under a configured build tree.
- In this test corpus, directory-level `CMakeLists.txt` files usually provide the minimal project context needed for `include()`-driven or script-driven checks.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `set()`, `if()`, `endif()`, `message()`, `cmake_minimum_required()`, `else()`.
- Notable variables or symbolic tokens present in the file: `OFF`, `STREQUAL`, `OR`, `CMP0198`, `NEW`.

## Control Flow
- Control flow is driven by `if()` branches; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include` subtree and therefore depends on the shared RunCMake testing conventions for that suite.

## Integration Points
- The main integration point is the `RunCMake/include` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Include-behavior tests are sensitive to policy transitions and to differences between script mode, project mode, and subdirectory evaluation contexts.

## Test/Build Signals
- This artifact contributes to `RunCMake/include` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include STATUS: CMakeLists\.txt: '${CMAKE_PARENT_LIST_FILE}', showing that the script encodes its own pass/fail conditions.
- Command usage such as `set()`, `if()`, `endif()`, `message()`, `cmake_minimum_required()`, `else()` indicates whether the file contributes at configure time, script time, or post-build verification time.
