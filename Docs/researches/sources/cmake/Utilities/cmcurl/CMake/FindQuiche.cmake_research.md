# Research: sources/cmake/Utilities/cmcurl/CMake/FindQuiche.cmake

## Purpose
This module finds the quiche QUIC library and wraps it as `CURL::quiche` for cmcurl use.

## Important APIs/Data Structures
Inputs are `QUICHE_INCLUDE_DIR` and `QUICHE_LIBRARY`. Outputs are `QUICHE_FOUND`, `QUICHE_VERSION`, `_quiche_*` variables, and interface target `CURL::quiche`.

## Control Flow
It uses pkg-config when possible; otherwise it performs a simple manual `find_path` for `quiche.h` and `find_library` for `quiche`, validates the result, and exports an interface target. Unlike many other modules, manual mode does not derive a version.

## Dependencies
The script depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and a host quiche installation. It is one of the simpler dependency modules in the subset.

## Integration Points
When cmcurl is configured for quiche-based HTTP/3 support, downstream targets can link `CURL::quiche` and receive include and library settings through the imported target.

## Risks
Lack of manual version extraction means downstream configuration cannot distinguish quiche versions unless pkg-config provided one. The module also does not model any additional Rust/C toolchain baggage quiche builds may require outside the resolved library.

## Test/Build Signals
The primary signal is configure-time success with `QUICHE_FOUND` and target creation. Runtime validation is outside this subset.
