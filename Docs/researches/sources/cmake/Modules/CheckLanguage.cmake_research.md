# Research: sources/cmake/Modules/CheckLanguage.cmake

## Purpose
Implements `check_language(<lang>)`, a configure-time probe that spins up a nested test project to discover whether CMake can enable a requested language and which compiler it would use.

## Important APIs/Data Structures
Public API: `macro(check_language lang)`. Important data structures are the generated `CMakeFiles/Check<lang>/CMakeLists.txt` test project, the emitted `result.cmake`, and cache variables such as `CMAKE_<LANG>_COMPILER`, `CMAKE_<LANG>_HOST_COMPILER`, and `CMAKE_<LANG>_PLATFORM`.

## Control Flow
If the target compiler variable is not already defined, the macro logs a check start, wipes the old scratch directory, serializes current module path and already enabled language state into a tiny nested project, then runs `cmake` on that project with the current generator, toolset, and optional toolchain/platform flags. After including the generated `result.cmake`, it caches the discovered compiler paths and reports pass/fail status.

## Dependencies
The module depends on `cmake_policy(CMP0126 NEW)`, `execute_process()`, the current generator metadata, optional `CMAKE_TOOLCHAIN_FILE`, and any already enabled languages that must be propagated into the nested check project.

## Integration Points
This is the bridge between a configure script that wants optional language support and the normal `enable_language()` pipeline. Its output variables are then consumed directly by project logic before deciding whether to call `enable_language()`.

## Risks
Because it runs a nested CMake configure, generator mismatches, stale cache state, or missing toolchain propagation can lead to misleading results. It also mutates cache entries for compiler paths, so a bad probe result persists until cleared.

## Test/Build Signals
Signals include the nested configure exit code, the generated `result.cmake`, `CHECK_PASS` or `CHECK_FAIL` messages, and the final cached compiler variables.
