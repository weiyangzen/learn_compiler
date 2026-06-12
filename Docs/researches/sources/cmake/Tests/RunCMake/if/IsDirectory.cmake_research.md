# Research: sources/cmake/Tests/RunCMake/if/IsDirectory.cmake

## Purpose
- This is a narrow CMake regression script used by the `RunCMake` test suite to trigger one behavior and make the resulting control flow observable.
- The file is intentionally self-contained so that failures point to a single language or command feature rather than a larger project graph.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `if()`, `message()`, `else()`, `endif()`.
- Notable variables or symbolic tokens present in the file: `IS_DIRECTORY`, `CMAKE_CURRENT_SOURCE_DIR`, `STATUS`, `FATAL_ERROR`.

## Control Flow
- Control flow is driven by `if()` branches; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/if` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/if/IsDirectory-stdout.txt`, `sources/cmake/Tests/RunCMake/if/IsDirectoryLong-stdout.txt`, `sources/cmake/Tests/RunCMake/if/IsDirectoryLong.cmake`.

## Integration Points
- The main integration point is the `RunCMake/if` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Parser and control-structure tests can break when grammar diagnostics, policy defaults, or variable scope rules evolve.

## Test/Build Signals
- This artifact contributes to `RunCMake/if` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include STATUS: CMAKE_CURRENT_SOURCE_DIR exists, tested with trailing slash; FATAL_ERROR: CMAKE_CURRENT_SOURCE_DIR does not exist!, showing that the script encodes its own pass/fail conditions.
- Command usage such as `if()`, `message()`, `else()`, `endif()` indicates whether the file contributes at configure time, script time, or post-build verification time.
