# Research: sources/cmake/Modules/CMakeNinjaFindMake.cmake

## Purpose
This helper locates a Ninja-compatible build executable and stores it as `CMAKE_MAKE_PROGRAM`. It supports both `ninja`, `ninja-build`, and `samu` style frontends.

## Important APIs/data structures
The only key variable is `CMAKE_MAKE_PROGRAM`, which is set via `find_program` using candidate names `ninja-build`, `ninja`, and `samu`, with `NAMES_PER_DIR` enabled.

## Control flow
The module runs a single `find_program` lookup over the supported Ninja executable names and caches the result. It then marks the cache entry advanced.

## Dependencies
It depends on a compatible Ninja executable being installed and visible to `find_program`. No other helper modules or templates are involved.

## Integration points
Ninja generators include this file to determine the build driver used by `cmake --build`, IDE integration, and generator-side helper defaults. The resolved executable also influences availability of compile-command export and related generic-system defaults.

## Risks
The file assumes any found `ninja`, `ninja-build`, or `samu` binary is sufficiently compatible with the generator output. If an incompatible variant is found first, the configure phase does not detect that mismatch.

## Test/build signals
Success yields a populated `CMAKE_MAKE_PROGRAM` pointing at a Ninja-family executable. Failure is generally deferred until the generator or build step tries to invoke the missing tool.
