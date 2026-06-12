# Research: sources/cmake/Modules/CMakeDetermineRCCompiler.cmake

## Purpose
This module locates the Windows resource compiler, chooses an output extension compatible with the selected tool, and writes the `CMakeRCCompiler.cmake` snapshot. It is a lightweight language-enablement step for `.rc` compilation.

## Important APIs/data structures
The important variables are `CMAKE_RC_COMPILER`, `CMAKE_RC_COMPILER_ARG1`, the temporary candidate lists `_CMAKE_RC_COMPILER_LIST` and `_CMAKE_RC_COMPILER_FALLBACK`, the derived `CMAKE_RC_OUTPUT_EXTENSION`, and the final `CMAKE_RC_COMPILER_ENV_VAR` value `RC`.

## Control flow
If no RC compiler is fixed already, the file first honors the `RC` environment variable, then a generator-provided default, then falls back to `rc`. It uses `find_program` to resolve the compiler, optionally preserves a fallback cache entry, marks the compiler advanced, inspects the executable basename to choose `.obj` for `windres` versus `.res` otherwise, and writes the configured compiler snapshot.

## Dependencies
The file relies on standard CMake path handling, `find_program`, and the `CMakeRCCompiler.cmake.in` template. It does not use compiler-id probing or binutils discovery because RC support is modeled as simple tool selection plus per-tool output extension logic.

## Integration points
Its output feeds into `CMakeRCInformation.cmake` and generator code that emit RC compile rules. The configured compiler snapshot is reused in later configuration passes and keeps RC tool selection stable across re-runs.

## Risks
The module assumes basename-based extension mapping is enough, which is true for `windres` versus `rc` but not for arbitrary third-party resource compilers. It also trusts environment or generator-specified tool names without further behavioral validation, so later RC compilation may fail even after successful discovery.

## Test/build signals
Success results in a non-empty `CMAKE_RC_COMPILER`, a chosen `CMAKE_RC_OUTPUT_EXTENSION`, and a generated `CMakeRCCompiler.cmake`. Failures are usually explicit fatal errors for a bad `RC` environment path or later build errors when the selected RC executable does not support the expected flags.
