# Research: sources/cmake/Utilities/cmcurl/CMake/FindNGHTTP2.cmake

## Purpose
This module discovers nghttp2 for HTTP/2 support and exports it as `CURL::nghttp2`.

## Important APIs/Data Structures
Inputs are `NGHTTP2_INCLUDE_DIR`, `NGHTTP2_LIBRARY`, and `NGHTTP2_USE_STATIC_LIBS`. Outputs are `NGHTTP2_FOUND`, `NGHTTP2_VERSION`, `_nghttp2_*` variables, and `CURL::nghttp2`.

## Control Flow
The script checks pkg-config first, then optional upstream CMake config, and finally manual `find_path`/`find_library` discovery with version extraction from `nghttp2ver.h`. Static mode adds `-DNGHTTP2_STATICLIB` and prefers static library names. A successful result is wrapped in an interface imported target.

## Dependencies
It depends on `PkgConfig`, optional upstream nghttp2 config files, `FindPackageHandleStandardArgs`, and installed nghttp2 headers/libraries.

## Integration Points
The imported target is consumed by cmcurl when enabling HTTP/2 support. It also propagates pkg-config module names into interface properties for packaging generation.

## Risks
Static versus shared mode changes both compile flags and candidate library names, so environment mismatch can cause confusing failures. Manual version parsing depends on `nghttp2ver.h` being installed.

## Test/Build Signals
A successful configure yields `NGHTTP2_FOUND` and `CURL::nghttp2`. Later link success depends on any transitive dependencies being correctly modeled by the chosen discovery path.
