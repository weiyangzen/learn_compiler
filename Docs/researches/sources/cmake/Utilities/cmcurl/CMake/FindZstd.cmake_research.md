# Research: sources/cmake/Utilities/cmcurl/CMake/FindZstd.cmake

## Purpose
This module discovers zstd and exports it as `CURL::zstd`, with compatibility handling for deprecated variable names and older upstream CMake package layouts.

## Important APIs/Data Structures
Inputs are `ZSTD_INCLUDE_DIR`, `ZSTD_LIBRARY`, `ZSTD_USE_STATIC_LIBS`, and deprecated aliases `Zstd_INCLUDE_DIR` and `Zstd_LIBRARY`. Outputs are `ZSTD_FOUND`, `ZSTD_VERSION`, `_zstd_*` variables, and interface target `CURL::zstd`.

## Control Flow
The script first maps deprecated variables, then tries pkg-config, then optional upstream `Zstd` CMake config while explicitly rejecting configs older than v1.4.5 that lack the expected targets. If those fail, it manually finds the header/library, extracts version components from `zstd.h`, validates the result, chooses the appropriate static or shared target/library, and exports `CURL::zstd`.

## Dependencies
It depends on `PkgConfig`, optional upstream Zstd config files, `FindPackageHandleStandardArgs`, and a system zstd installation. Static mode changes the candidate library names.

## Integration Points
cmcurl consumers can link `CURL::zstd` for compression support and inherit whatever discovery backend provided the dependency. The interface target also preserves pkg-config module metadata when relevant.

## Risks
The explicit rejection of older Zstd configs is important because those packages may exist but not provide usable targets. Manual version synthesis assumes stable version macros in `zstd.h`, and static/shared target naming still varies across upstream releases.

## Test/Build Signals
The configure step provides the critical signals: status messages, `ZSTD_FOUND`, and the imported target. The module is defensive enough to fail early on unsupported upstream config layouts.
