# Research: sources/cmake/Utilities/cmcurl/CMake/FindCares.cmake

## Purpose
This module discovers the c-ares asynchronous DNS dependency and exports it as `CURL::cares`. It supports pkg-config, CMake package config, and manual header/library fallback.

## Important APIs/Data Structures
Inputs include `CARES_INCLUDE_DIR`, `CARES_LIBRARY`, and `CARES_USE_STATIC_LIBS`. Outputs include `CARES_FOUND`, `CARES_VERSION`, `_cares_*` variables, and the imported target `CURL::cares`.

## Control Flow
The script first tries pkg-config when enabled, then `find_package(c-ares CONFIG QUIET)` when CMake config lookup is enabled, and finally manual `find_path`/`find_library` fallback. In the manual path it parses `ares_version.h` to synthesize a semantic version. On Windows it appends `iphlpapi` before creating the interface imported target.

## Dependencies
It depends on `PkgConfig`, optional upstream `c-ares` CMake config files, `FindPackageHandleStandardArgs`, and the c-ares headers/libraries. Static mode adds `-DCARES_STATICLIB`.

## Integration Points
Consumers link `CURL::cares` to inherit include paths, compile flags, and dependent system libraries. This module affects whether cmcurl can build with async DNS resolver support.

## Risks
There are three distinct discovery strategies, so environment-specific differences can lead to different link interfaces. The version parsing path assumes `ares_version.h` layout, and the Windows-specific extra library means cross-platform parity depends on this script being used consistently.

## Test/Build Signals
Configure-time status messages identify whether pkg-config, CMake config, or manual detection succeeded. The presence of `CURL::cares` and a true `CARES_FOUND` is the operative build signal.
