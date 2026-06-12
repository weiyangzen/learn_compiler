# Research: sources/cmake/Tests/RunCMake/find_path/Registry-query.cmake

## Purpose
- This script isolates one `find_path()` behavior, such as environment search order, registry lookup, validator hooks, or required/optional failure handling.
- It exists to pin down search semantics with a minimal filesystem fixture and explicit status messages.

## Important APIs/Data Structures
- Primary CMake commands or callable entry points visible here: `function()`, `cmake_language()`, `if()`, `NOT()`, `message()`, `endif()`, `endfunction()`, `cmake_policy()`, `set()`, `unset()`.
- Notable variables or symbolic tokens present in the file: `CHECK`, `EVAL`, `CODE`, `NOT`, `SEND_ERROR`, `SET`, `CMP0134`, `NEW`, `HKCU`, `CLSID`.

## Control Flow
- Control flow is driven by `if()` branches; local `function()` definitions; a `find_path()` search followed by cache/status checks; diagnostic `message()` assertions.

## Dependencies
- The file belongs to the `sources/cmake/Tests/RunCMake/find_path` subtree and therefore depends on the shared RunCMake testing conventions for that suite.
- Nearby companion artifacts in the same scenario include `sources/cmake/Tests/RunCMake/find_path/Registry-query-stderr.txt`.

## Integration Points
- The main integration point is the `RunCMake/find_path` harness, which executes or references this file as part of an isolated regression scenario.

## Risks
- Search-command tests are exposed to platform path semantics, environment inheritance, registry availability, and cache behavior, which can make failures host-dependent.

## Test/Build Signals
- This artifact contributes to `RunCMake/find_path` regression coverage, so its primary signal is whether the surrounding case continues to configure, build, or fail in the expected way.
- Command usage such as `function()`, `cmake_language()`, `if()`, `NOT()`, `message()`, `endif()` indicates whether the file contributes at configure time, script time, or post-build verification time.
