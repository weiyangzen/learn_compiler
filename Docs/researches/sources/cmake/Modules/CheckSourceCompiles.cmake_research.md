# Research: sources/cmake/Modules/CheckSourceCompiles.cmake

## Purpose
Provides a language-specific compile probe wrapper that asks the shared source-compilation checker whether a complete source snippet can be built.

## Important APIs/Data Structures
Public entry point: function CHECK_SOURCE_COMPILES. The wrapper delegates into `cmake_check_source_compiles(<lang> ...)` from `Internal/CheckSourceCompiles`, and accepts optional controls such as `FAIL_REGEX` or `SRC_EXT` via `ARGN`.

## Control Flow
After loading the shared checker, the file maps the wrapper name to a fixed language and forwards the source text, result variable, and any optional arguments unchanged. The actual `try_compile()` logic lives in the internal helper, not in this wrapper.

## Dependencies
Direct includes are CheckSourceCompiles, CMakePushCheckState, Internal/CheckSourceCompiles. Runtime dependencies are the enabled compiler for the wrapper language plus any `CMAKE_REQUIRED_*` variables set by the caller.

## Integration Points
These wrappers are used heavily in configure-time feature tests where projects want a simple language-specific API instead of manually naming the language each time.

## Risks
All of the normal probe risks apply: cross-compiling can hide link issues, noisy compiler diagnostics can trigger `FAIL_REGEX`, and global required flags/libraries can turn an otherwise valid source snippet into a false negative.

## Test/Build Signals
The signal is the cache variable set by the underlying compile probe. A pass means the snippet compiled or linked under the configured checker settings.
