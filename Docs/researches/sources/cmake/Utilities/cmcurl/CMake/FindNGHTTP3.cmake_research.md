# Research: sources/cmake/Utilities/cmcurl/CMake/FindNGHTTP3.cmake

## Purpose
This module finds nghttp3 for HTTP/3 support and exposes it as `CURL::nghttp3`.

## Important APIs/Data Structures
Inputs are `NGHTTP3_INCLUDE_DIR`, `NGHTTP3_LIBRARY`, and `NGHTTP3_USE_STATIC_LIBS`. Outputs are `NGHTTP3_FOUND`, `NGHTTP3_VERSION`, `_nghttp3_*` variables, and `CURL::nghttp3`.

## Control Flow
The script follows the standard curl dependency pattern: pkg-config first, optional upstream CMake config second, then manual path/library discovery. In manual mode it extracts `NGHTTP3_VERSION` from `nghttp3/version.h`, applies `-DNGHTTP3_STATICLIB` in static mode, validates the result, and exports an interface target.

## Dependencies
It depends on `PkgConfig`, optional nghttp3 CMake config files, `FindPackageHandleStandardArgs`, and installed nghttp3 development files.

## Integration Points
cmcurl uses the resulting imported target when HTTP/3 support is enabled. The module’s interface properties allow downstream packaging logic to retain the original pkg-config module name.

## Risks
Like the nghttp2 module, behavior differs between static and shared builds, and transitive dependencies may vary by discovery path. Manual version extraction depends on the upstream header staying stable.

## Test/Build Signals
Configuration success is indicated by `NGHTTP3_FOUND` and the created `CURL::nghttp3` target. There is no direct runtime test in this subset.
