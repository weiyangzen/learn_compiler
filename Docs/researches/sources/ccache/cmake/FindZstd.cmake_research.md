# Research: sources/ccache/cmake/FindZstd.cmake

## Purpose
This finder resolves Zstandard compression support, either from the system or by downloading and integrating a static upstream build.

## Important APIs/Data Structures
- Search variables: `ZSTD_INCLUDE_DIR`, `ZSTD_LIBRARY`.
- Target: `dep_zstd`, created as an imported target for system installs or aliased to `libzstd_static` for downloaded builds.
- Download-mode build knobs: `ZSTD_BUILD_PROGRAMS`, `ZSTD_BUILD_SHARED`, `ZSTD_BUILD_STATIC`, `ZSTD_BUILD_TESTS`, `ZSTD_LEGACY_SUPPORT`.

## Control Flow
The script checks the system installation first, otherwise in `AUTO` or `DOWNLOAD` mode it fetches a pinned zstd release, temporarily overrides `BUILD_SHARED_LIBS`, and integrates zstd’s CMake project, with a compatibility branch for CMake versions older than 3.28.

## Dependencies
It depends on `FetchContent`, `register_dependency`, network access for downloads, and zstd’s upstream CMake build files.

## Integration Points
- Required from `Dependencies.cmake`.
- `ccache_framework` links `dep_zstd` privately because compression is an implementation concern.

## Risks
This module mutates several cache-ish build variables around a nested dependency project and must carefully restore them. Upstream zstd CMake behavior or future CMake policy changes could break that integration.

## Test/Build Signals
Configuration output describing system or downloaded zstd origin, plus successful linkage of `ccache_framework`, are the primary signals.
