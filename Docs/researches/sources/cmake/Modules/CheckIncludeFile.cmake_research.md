# Research: sources/cmake/Modules/CheckIncludeFile.cmake

## Purpose
Checks whether a single C header can be included and compiled under the current toolchain, with optional required include, link, and policy-controlled library state.

## Important APIs/Data Structures
Public API: `macro(CHECK_INCLUDE_FILE INCLUDE VARIABLE)`. Important data include the generated test source, `CHECK_INCLUDE_FILE_C_INCLUDE_DIRS`, `MACRO_CHECK_INCLUDE_FILE_FLAGS`, saved/restored `CMAKE_C_FLAGS`, and optional link additions derived from `CMAKE_REQUIRED_LINK_OPTIONS`, `CMAKE_REQUIRED_LIBRARIES`, and `CMAKE_REQUIRED_LINK_DIRECTORIES`.

## Control Flow
The macro only runs when the cache variable is undefined. It builds a small source that includes the requested header, derives compile/link context from `CMAKE_REQUIRED_*`, emits a start message, and uses `try_compile()` to see whether the header is usable. It then caches the result and restores any temporary state.

## Dependencies
Direct includes visible in this file include `CMakePushCheckState`, and the probe depends on an enabled C compiler plus any caller-supplied required include or library state.

## Integration Points
Projects typically use this during configure-time platform adaptation, especially for POSIX or libc header detection.

## Risks
Single-header probes can still mislead when the header is only valid with feature macros, accompanying headers, or policy-sensitive required libraries. This module explicitly carries policy handling and state-restoration complexity because of those edge cases.

## Test/Build Signals
The resulting cache variable and configure log messages are the main signals. A pass means the generated test translation unit built successfully with the chosen context.
