# Research: sources/cmake/Tests/RunCMake/find_program/NO_CACHE.cmake

## Purpose
- This script isolates one `find_program()` behavior, such as hint precedence, platform-specific executable handling, validator callbacks, or registry integration.
- The test keeps state local so the harness can compare stdout/stderr fixtures without unrelated project noise.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `find_program()`, `if()`, `message()`, `endif()`, `cmake_policy()`.
- Notable variables or symbolic tokens present in the file: `PROG_A`, `NAMES`, `PATHS`, `CMAKE_CURRENT_SOURCE_DIR`, `NO_CACHE`, `NO_DEFAULT_PATH`, `DEFINED`, `CACHE`, `SEND_ERROR`, `STATUS`.

## Control Flow
- Control flow is driven by `if()` branches; a `find_program()` search followed by cache/status checks; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_program` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_program/NO_CACHE-stderr.txt`, `sources/cmake/Tests/RunCMake/find_program/NO_CACHE-stdout.txt`.

## Integration Points
- The main integration point is the `RunCMake/find_program` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Search-command tests are exposed to platform path semantics, environment inheritance, registry availability, and cache behavior, which can make failures host-dependent.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_program` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include SEND_ERROR: Cache variable defined: PROG_A; STATUS: PROG_A='${PROG_A}'; SEND_ERROR: Cache variable defined: PROG_AandN, showing that the script encodes its own pass/fail conditions.
- Command usage such as `find_program()`, `if()`, `message()`, `endif()`, `cmake_policy()` indicates whether the file contributes at configure time, script time, or post-build verification time.
