# Research: sources/cmake/Tests/RunCMake/include_guard/Scripts/DirScript.cmake

## Purpose
- This is a narrow CMake regression script used by the `RunCMake` test suite to trigger one behavior and make the resulting control flow observable.
- The file is intentionally self-contained so that failures point to a single language or command feature rather than a larger project graph.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `include_guard()`, `set()`, `get_property()`, `if()`, `set_property()`, `else()`, `math()`, `endif()`.
- Notable variables or symbolic tokens present in the file: `DIRECTORY`, `DIR_SCRIPT_COUNT`, `GLOBAL`, `PROPERTY`, `SET`, `NOT`, `EXPR`.

## Control Flow
- Control flow is driven by `if()` branches.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/include_guard` subtree and therefore depends on the shared RunCMake testing conventions for that suite.

## Integration Points
- The main integration point is the `RunCMake/include_guard` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Include-behavior tests are sensitive to policy transitions and to differences between script mode, project mode, and subdirectory evaluation contexts.

## Test/Build Signals
- This artifact contributes to `RunCMake/include_guard` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `include_guard()`, `set()`, `get_property()`, `if()`, `set_property()`, `else()` indicates whether the file contributes at configure time, script time, or post-build verification time.
