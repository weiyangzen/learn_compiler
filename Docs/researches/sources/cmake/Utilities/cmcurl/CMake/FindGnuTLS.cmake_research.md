# Research: sources/cmake/Utilities/cmcurl/CMake/FindGnuTLS.cmake

## Purpose
This module discovers the GnuTLS TLS backend and presents it as `CURL::gnutls` for cmcurl consumers.

## Important APIs/Data Structures
Inputs are `GNUTLS_INCLUDE_DIR` and `GNUTLS_LIBRARY`. Outputs are `GNUTLS_FOUND`, `GNUTLS_VERSION`, internal `_gnutls_*` variables, and the imported interface target `CURL::gnutls`.

## Control Flow
The script prefers pkg-config when allowed and no explicit paths are provided. Failing that, it performs manual `find_path`/`find_library` discovery and extracts `GNUTLS_VERSION` from `gnutls/gnutls.h` before validating the result with `find_package_handle_standard_args`. A found package becomes an interface imported target carrying include paths and link libraries.

## Dependencies
It depends on `PkgConfig`, `FindPackageHandleStandardArgs`, and a host installation of GnuTLS headers and libraries. There is no static-library special case here.

## Integration Points
Other cmcurl build logic can switch to the GnuTLS backend by linking `CURL::gnutls`. The target also carries pkg-config module metadata for generated libcurl packaging.

## Risks
Manual version extraction depends on a specific preprocessor define in `gnutls.h`, so header layout changes could degrade version reporting while still finding the library. Since the module exports only one library variable, any transitive system dependencies must come from the found package or system linker defaults.

## Test/Build Signals
Configuration status messages and a true `GNUTLS_FOUND` are the primary signals. The build will fail later if the located library lacks required transitive dependencies.
