# Research: sources/cmake/Modules/CheckIncludeFileCXX.cmake

## Purpose
Checks whether a single C++ header can be included and compiled under the active C++ toolchain.

## Important APIs/Data Structures
Public API: `macro(CHECK_INCLUDE_FILE_CXX INCLUDE VARIABLE)`. Important data include the generated source content, `CHECK_INCLUDE_FILE_CXX_INCLUDE_DIRS`, `MACRO_CHECK_INCLUDE_FILE_FLAGS`, saved `CMAKE_CXX_FLAGS`, and optional `_CIF_LINK_OPTIONS` / `_CIF_LINK_DIRECTORIES` state.

## Control Flow
The macro composes a one-header test source, injects optional required include and link state, runs `try_compile()` with the active C++ compiler, and caches success or failure while printing `CHECK_START` / `CHECK_PASS` / `CHECK_FAIL` messages when not quiet.

## Dependencies
It depends on an enabled C++ compiler and any caller-supplied `CMAKE_REQUIRED_*` state. Unlike the C variant, the implementation is centered on the C++ toolchain variables.

## Integration Points
It is used during configure-time portability checks for C++ standard library or platform-specific headers.

## Risks
Headers that require extra feature macros, a specific language standard, or companion includes can still fail even when the file exists, so this probe measures usability under the exact active test context rather than mere filesystem presence.

## Test/Build Signals
The cache variable written by `try_compile()` is the primary signal, with configure-log messages providing human-readable diagnostics.
