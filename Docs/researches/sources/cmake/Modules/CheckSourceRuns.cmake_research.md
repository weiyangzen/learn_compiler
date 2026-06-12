# Research: sources/cmake/Modules/CheckSourceRuns.cmake

## Purpose
Provides a language-specific compile-and-run probe wrapper that asks the shared source-run checker whether a complete source snippet both builds and executes.

## Important APIs/Data Structures
Public entry point: function CHECK_SOURCE_RUNS. The wrapper delegates into `cmake_check_source_runs(<lang> ...)` from `Internal/CheckSourceRuns`. Several of these legacy wrappers also set `_CheckSourceRuns_old_signature` to preserve older calling semantics.

## Control Flow
The file loads the shared run checker, optionally marks legacy signature mode, and forwards the source text, result variable, and extra arguments. The actual `try_run()` or equivalent work is handled by the internal implementation.

## Dependencies
Direct includes are CheckSourceRuns, CMakePushCheckState, Internal/CheckSourceRuns. Successful use depends on the target language being enabled and on the current platform being able to execute produced test binaries, which is often not true for cross-compiles.

## Integration Points
Projects use these wrappers for configure-time runtime capability checks when compile success alone is insufficient.

## Risks
Runtime probes are inherently less stable than compile-only probes: they break under cross-compiling, sandboxed test environments, or when the temporary executable has unexpected runtime dependencies.

## Test/Build Signals
The result cache variable is the primary signal. The internal checker also typically records compile or execution output for diagnostics when the run fails.
