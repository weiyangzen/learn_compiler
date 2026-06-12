# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibuv.cmake

## Purpose
This module discovers libuv for cmcurl and wraps it in the imported target `CURL::libuv`.

## Important APIs/Data Structures
Inputs are `LIBUV_INCLUDE_DIR` and `LIBUV_LIBRARY`. Outputs are `LIBUV_FOUND`, `LIBUV_VERSION`, `_libuv_*` variables, and `CURL::libuv`.

## Control Flow
The script uses pkg-config if possible, otherwise falls back to `find_path`/`find_library` and extracts version components from `uv/version.h`. It validates the discovery result with `find_package_handle_standard_args` and exports an interface imported target with compile/link metadata.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and an installed libuv development package. Manual version synthesis assumes the split major/minor/patch macros exist in `uv/version.h`.

## Integration Points
The resulting target can be consumed by cmcurl features or tests that integrate with libuv-based event loops. It also follows the same interface-target pattern as the other dependency modules.

## Risks
Because only a single library is searched, any platform-specific transitive dependencies must be resolved elsewhere. Version parsing is macro-name dependent and may lag upstream header layout changes.

## Test/Build Signals
`LIBUV_FOUND` and target creation are the main configure-time signals. There is no file-local runtime validation in this subset.
