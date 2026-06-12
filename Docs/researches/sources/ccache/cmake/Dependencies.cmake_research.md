# Research: sources/ccache/cmake/Dependencies.cmake

## Purpose
This central dependency module defines how third-party packages are resolved and then requires the subset of dependencies needed for the configured ccache build.

## Important APIs/Data Structures
- User-facing cache variable: `DEPS` with values `AUTO`, `DOWNLOAD`, `LOCAL`.
- Compatibility guard: fatal error if deprecated `OFFLINE` is set.
- Required packages: `Blake3`, `Fmt`, `TlExpected`, `Xxhash`, `Zstd`, optional `CppHttplib`, `Doctest`, and `Hiredis` based on build flags.

## Control Flow
The script applies CMake policy `CMP0135` when available, validates `OFFLINE`, initializes `DEPS`, coerces it to `LOCAL` if `FETCHCONTENT_FULLY_DISCONNECTED` is set, and then issues `find_package(... MODULE REQUIRED)` calls gated by feature options.

## Dependencies
It depends on the custom `Find*.cmake` modules in the same directory and on feature flags such as `HTTP_STORAGE_BACKEND`, `ENABLE_TESTING`, and `REDIS_STORAGE_BACKEND`.

## Integration Points
- This is the entry point that activates the dependency finder modules.
- CI scripts often pass `-D DEPS=DOWNLOAD` to force hermetic dependency retrieval.

## Risks
Feature-dependent dependency graphs can fail late if options and package availability disagree. The deprecated `OFFLINE` guard is intentionally hard-fail, which is useful but can surprise older automation.

## Test/Build Signals
Configuration success and the package-resolution messages emitted by downstream `Find*.cmake` modules are the main signals.
