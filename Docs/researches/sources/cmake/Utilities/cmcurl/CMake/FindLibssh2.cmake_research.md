# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibssh2.cmake

## Purpose
This module locates libssh2 and makes it available as `CURL::libssh2`, supporting pkg-config, upstream CMake configs, and manual fallback.

## Important APIs/Data Structures
Inputs are `LIBSSH2_INCLUDE_DIR`, `LIBSSH2_LIBRARY`, and `LIBSSH2_USE_STATIC_LIBS`. Outputs are `LIBSSH2_FOUND`, `LIBSSH2_VERSION`, `_libssh2_*` variables, and `CURL::libssh2`.

## Control Flow
The module tries pkg-config first, then `find_package(libssh2 CONFIG QUIET)` if enabled, and finally manual `find_path`/`find_library` plus version extraction from `libssh2.h`. Depending on static mode it selects either static or shared imported upstream targets or candidate library names, then exports a uniform interface target.

## Dependencies
It depends on `PkgConfig`, optional upstream `libssh2` CMake config files, `FindPackageHandleStandardArgs`, and the local libssh2 installation.

## Integration Points
cmcurl targets can link `CURL::libssh2` regardless of how libssh2 was discovered. The module also preserves pkg-config module metadata for downstream package generation.

## Risks
Different discovery backends can provide different transitive dependency information, which can matter for static linking. Manual version parsing assumes the public header exports `LIBSSH2_VERSION` in the expected format.

## Test/Build Signals
The configure step provides clear signals through status output and `LIBSSH2_FOUND`. The imported target abstraction reduces later build variability once discovery succeeds.
