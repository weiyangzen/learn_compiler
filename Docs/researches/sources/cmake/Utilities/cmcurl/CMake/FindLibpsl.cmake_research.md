# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibpsl.cmake

## Purpose
This module finds libpsl for cmcurl and wraps it in `CURL::libpsl`, supporting public-suffix-list features with a consistent target interface.

## Important APIs/Data Structures
Inputs are `LIBPSL_INCLUDE_DIR` and `LIBPSL_LIBRARY`. Outputs include `LIBPSL_FOUND`, `LIBPSL_VERSION`, `_libpsl_*` variables, and imported target `CURL::libpsl`.

## Control Flow
The script prefers pkg-config when enabled, but only accepts that path if `_libpsl_INCLUDE_DIRS` is populated. Otherwise it manually finds the header and library, extracts `PSL_VERSION` from `libpsl.h`, validates the result, and emits the interface target.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and a usable libpsl installation. The explicit check for include dirs shows awareness that pkg-config may sometimes report an incomplete result.

## Integration Points
Later build code can link `CURL::libpsl` and receive include and library settings without worrying about how the dependency was found. It also contributes module metadata for libcurl package generation.

## Risks
The extra `_libpsl_INCLUDE_DIRS` guard means pkg-config results that locate the library but omit headers are rejected, which is safer but can surprise environment maintainers. Manual mode again depends on a specific version macro in the public header.

## Test/Build Signals
Successful configuration is indicated by `LIBPSL_FOUND` and target creation. Misconfigured pkg-config environments fall back to manual discovery rather than silently succeeding with incomplete data.
