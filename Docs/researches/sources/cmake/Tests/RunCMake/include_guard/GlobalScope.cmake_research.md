# Research: sources/cmake/Tests/RunCMake/include_guard/GlobalScope.cmake

## Purpose
- This is a narrow CMake regression script used by the `RunCMake` test suite to trigger one behavior and make the resulting control flow observable.
- The file is intentionally self-contained so that failures point to a single language or command feature rather than a larger project graph.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `set()`, `add_subdirectory()`, `include()`, `get_property()`, `if()`, `message()`, `endif()`.
- Notable variables or symbolic tokens present in the file: `CMAKE_MODULE_PATH`, `CMAKE_SOURCE_DIR`, `GLOBAL`, `PROPERTY`, `GLOB_SCRIPT_COUNT`, `NOT`, `EQUAL`, `FATAL_ERROR`.

## Control Flow
- Control flow is driven by `if()` branches; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include_guard` subtree and therefore depends on the shared RunCMake testing conventions for that suite.

## Integration Points
- The main integration point is the `RunCMake/include_guard` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Include-behavior tests are sensitive to policy transitions and to differences between script mode, project mode, and subdirectory evaluation contexts.

## Test/Build Signals
- This artifact contributes to `RunCMake/include_guard` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include FATAL_ERROR: Wrong GLOB_SCRIPT_COUNT value: ${glob_count}, expected: 1, showing that the script encodes its own pass/fail conditions.
- Command usage such as `set()`, `add_subdirectory()`, `include()`, `get_property()`, `if()`, `message()` indicates whether the file contributes at configure time, script time, or post-build verification time.
