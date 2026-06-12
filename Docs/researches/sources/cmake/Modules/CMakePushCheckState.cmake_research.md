# Research: sources/cmake/Modules/CMakePushCheckState.cmake

## Purpose
- Implements a small stack discipline around `CMAKE_REQUIRED_*` and related variables so feature-check modules can make temporary changes without polluting later checks.

## Important APIs/Data Structures
- `CMAKE_RESET_CHECK_STATE` clears `CMAKE_EXTRA_INCLUDE_FILES`, `CMAKE_REQUIRED_INCLUDES`, `CMAKE_REQUIRED_DEFINITIONS`, `CMAKE_REQUIRED_LINK_OPTIONS`, `CMAKE_REQUIRED_LIBRARIES`, `CMAKE_REQUIRED_LINK_DIRECTORIES`, `CMAKE_REQUIRED_FLAGS`, and `CMAKE_REQUIRED_QUIET`.
- `CMAKE_PUSH_CHECK_STATE([RESET])` increments `_CMAKE_PUSH_CHECK_STATE_COUNTER` and snapshots each tracked variable into `_..._SAVE_<n>` variables.
- `CMAKE_POP_CHECK_STATE` restores the most recent snapshot and decrements the counter.

## Control Flow
- The module is protected by `include_guard(GLOBAL)` so the macros and stack counter are defined once per configure run.
- `PUSH` saves current values and optionally calls `cmake_reset_check_state()` when invoked with `RESET`.
- `POP` is intentionally defensive: it restores only when the counter is greater than zero, preventing underflow on unmatched pops.

## Dependencies
- Depends only on normal macro expansion, arithmetic, and the conventional `CMAKE_REQUIRED_*` variables used by CMake check modules.

## Integration Points
- Designed to wrap calls to modules such as `CheckSymbolExists`, `CheckTypeSize`, and similar probe helpers that honor the tracked variables.

## Risks
- The stack is manual; forgetting a `POP` leaves changed check settings in scope for later probes.
- Only the listed variables are isolated. Global toolchain flags like `CMAKE_<LANG>_FLAGS` still propagate regardless of this module.

## Test/Build Signals
- There are no emitted messages by default; correct behavior is visible indirectly through isolated probe results.
- Stack misuse does not raise fatal errors, so debugging relies on inspecting the tracked variables before and after push/pop pairs.
