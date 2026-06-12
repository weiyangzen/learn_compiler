# Research: sources/cmake/Utilities/cmcurl/CMake/FindNettle.cmake

## Purpose
This module locates nettle and exports it as `CURL::nettle`, supporting cmcurl features that require the cryptographic library.

## Important APIs/Data Structures
Inputs are `NETTLE_INCLUDE_DIR` and `NETTLE_LIBRARY`. Outputs are `NETTLE_FOUND`, `NETTLE_VERSION`, `_nettle_*` variables, and the interface target `CURL::nettle`.

## Control Flow
The script prefers pkg-config when available, otherwise manually finds `nettle/sha2.h` and the `nettle` library. In manual mode it parses `nettle/version.h` for major and minor version values, validates the discovery, and exports an interface imported target.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and a local nettle installation. The manual version path expects `nettle/version.h` to be installed.

## Integration Points
`CURL::nettle` can be consumed by TLS or crypto-related cmcurl configurations that depend on nettle. The imported target also preserves pkg-config module metadata for downstream packaging.

## Risks
Only major and minor version components are read, so patch-level precision is lost in manual mode. The module assumes a standalone `nettle` library and does not model any extra dependencies beyond what the chosen discovery backend returns.

## Test/Build Signals
The configure outcome is the main signal: `NETTLE_FOUND` plus target creation. Later compile/link stages confirm whether the discovered interface is sufficient.
