# Research: sources/ccache/cmake/FindXxhash.cmake

## Purpose
This module resolves xxHash, with the ability to download and build a static library when a suitable system version is unavailable.

## Important APIs/Data Structures
- Search variables: `XXHASH_INCLUDE_DIR`, `XXHASH_LIBRARY`.
- Built/imported target: `dep_xxhash`.
- Download path conditionally adds `xxh_x86dispatch.c` and defines `USE_XXH_DISPATCH` on x86_64/AMD64.

## Control Flow
The module first tries a system header/library and version check. If that fails and download mode is allowed, it fetches a pinned xxHash release with `FetchContent`, builds a static library from source, adds static-linking compile definitions, and links `ws2_32` on Windows.

## Dependencies
It depends on `FetchContent`, `register_dependency`, platform detection via `PLATFORM`, and network access in download mode.

## Integration Points
- Required from `Dependencies.cmake`.
- `ccache_framework` links `dep_xxhash` publicly for hashing support.

## Risks
The dispatch-source selection depends on a `PLATFORM` variable whose provenance is external to this file. If that variable is unset or inconsistent, architecture-optimized behavior can silently differ.

## Test/Build Signals
Configuration messages indicate system versus downloaded dependency origin. Successful compilation and linkage of hashing code are the decisive build signals.
