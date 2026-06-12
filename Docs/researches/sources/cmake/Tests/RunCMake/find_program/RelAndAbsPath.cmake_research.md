# Research: sources/cmake/Tests/RunCMake/find_program/RelAndAbsPath.cmake

## Purpose
- This script isolates one `find_program()` behavior, such as hint precedence, platform-specific executable handling, validator callbacks, or registry integration.
- The test keeps state local so the harness can compare stdout/stderr fixtures without unrelated project noise.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `function()`, `if()`, `string()`, `endif()`, `set()`, `endfunction()`, `strip_windows_path_prefix()`, `configure_file()`, `find_program()`, `message()`.
- Notable variables or symbolic tokens present in the file: `CMAKE_HOST_SYSTEM_NAME`, `MATCHES`, `REGEX`, `REPLACE`, `PARENT_SCOPE`, `CMAKE_CURRENT_SOURCE_DIR`, `COPYONLY`, `PROG_ABS`, `NAMES`, `PATHS`.

## Control Flow
- Control flow is driven by `if()` branches; local `function()` definitions; a `find_program()` search followed by cache/status checks; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_program` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_program/RelAndAbsPath-stdout.txt`.

## Integration Points
- The main integration point is the `RunCMake/find_program` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Search-command tests are exposed to platform path semantics, environment inheritance, registry availability, and cache behavior, which can make failures host-dependent.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_program` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Visible self-checks include STATUS: PROG_ABS='${PROG_ABS}'; STATUS: PROG_ABS_NPD='${PROG_ABS_NPD}'; STATUS: PROG_CWD='${PROG_CWD}', showing that the script encodes its own pass/fail conditions.
- Command usage such as `function()`, `if()`, `string()`, `endif()`, `set()`, `endfunction()` indicates whether the file contributes at configure time, script time, or post-build verification time.
