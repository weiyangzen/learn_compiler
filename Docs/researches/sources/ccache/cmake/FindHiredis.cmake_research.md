# Research: sources/ccache/cmake/FindHiredis.cmake

## Purpose
This finder resolves the Redis client library dependency, either from the system or by downloading and building a private static hiredis copy.

## Important APIs/Data Structures
- Search variables: `HIREDIS_INCLUDE_DIR`, `HIREDIS_LIBRARY`.
- Target: `dep_hiredis` as imported or locally built static library.
- Download path uses `FetchContent` and a manually curated source list rather than hiredis’s own CMake build.

## Control Flow
The module first checks for an adequate local hiredis installation. If unavailable and downloads are permitted, it fetches a pinned hiredis archive, materializes a static library from selected `.c` files, copies headers into an `include/hiredis` layout, and adds Windows-specific compile and link adjustments.

## Dependencies
It depends on `FetchContent`, network access in download mode, and `register_dependency`. On Windows it also requires `ws2_32`.

## Integration Points
- Activated only when `REDIS_STORAGE_BACKEND` is enabled.
- `src/ccache/CMakeLists.txt` links `dep_hiredis` into `ccache_framework` for remote Redis storage support.

## Risks
By bypassing hiredis’s upstream build, this module owns source-file selection and header layout adaptation; upstream hiredis changes could break the custom assembly. The download path is more robust than simple fallback messages because it fully creates the target.

## Test/Build Signals
Configuration logs distinguish `SYSTEM (...)` from `DOWNLOADED`. Successful Redis-backend compilation and linking are the downstream validation signals.
