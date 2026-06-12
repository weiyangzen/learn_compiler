# Research: sources/cmake/Modules/CMakeNMakeFindMake.cmake

## Purpose
This helper designates Microsoft's `nmake` as the build driver for NMake-based generators. It is a minimal cache initializer.

## Important APIs/data structures
The only relevant variable is `CMAKE_MAKE_PROGRAM`, set directly to `nmake` in the cache and marked advanced.

## Control flow
The file performs a direct cache assignment to `nmake` and then hides the cache entry with `mark_as_advanced`. There is no path resolution.

## Dependencies
It depends on `nmake` being available in the configured environment, usually via a Visual Studio developer prompt or equivalent setup. No local helpers are used.

## Integration points
NMake generators include this file so the rest of CMake invokes `nmake` for build steps. The selected value also feeds into IDE helper heuristics that inspect the make-program name.

## Risks
Since the module does no validation, a build can configure successfully outside an environment where `nmake` is actually on PATH. Resulting failures are deferred to the first real build invocation.

## Test/build signals
The direct configure-time signal is a cached `CMAKE_MAKE_PROGRAM` value of `nmake`. Practical failures show up later as command-not-found or environment errors during build.
