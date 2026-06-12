# Research: sources/cmake/Utilities/cmcurl/CMake/FindLibgsasl.cmake

## Purpose
This module discovers libgsasl for cmcurl and exports an imported interface target for SASL-related functionality.

## Important APIs/Data Structures
Inputs are `LIBGSASL_INCLUDE_DIR` and `LIBGSASL_LIBRARY`. Outputs are `LIBGSASL_FOUND`, `LIBGSASL_VERSION`, `_libgsasl_*` variables, and `CURL::libgsasl`.

## Control Flow
It first tries pkg-config on `libgsasl` when allowed and no explicit paths are supplied. Failing that, it runs `find_path` and `find_library`, extracts `GSASL_VERSION` from `gsasl-version.h`, validates the result with `find_package_handle_standard_args`, and creates `CURL::libgsasl`.

## Dependencies
The script depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and the host libgsasl installation. Manual version discovery assumes the installed header ships `gsasl-version.h`.

## Integration Points
Downstream cmcurl build logic can link `CURL::libgsasl` and inherit the same interface metadata pattern used by the other dependency modules. Packaging metadata also captures the pkg-config module name when pkg-config was the discovery path.

## Risks
The pkg-config success message prints `LIBGSASL_VERSION` even though that variable is only assigned in manual mode, so message content may be incomplete unless pkg-config populates it elsewhere. Otherwise the module is a straightforward two-path find script.

## Test/Build Signals
Success is signaled by `LIBGSASL_FOUND` and the presence of `CURL::libgsasl`. Configure-time failure occurs through the standard-args check.
