# Research: sources/cmake/Modules/FindGnuTLS.cmake

## Purpose
`FindGnuTLS.cmake` discovers the main GnuTLS development package, extracts a version from headers or pkg-config, and publishes a single imported target with include, compile-definition, and link-location metadata.

## Important APIs/Data Structures
Primary outputs are `GnuTLS_FOUND`, `GnuTLS_VERSION`, `GNUTLS_INCLUDE_DIRS`, `GNUTLS_LIBRARIES`, `GNUTLS_DEFINITIONS`, cache variables `GNUTLS_INCLUDE_DIR` and `GNUTLS_LIBRARY`, and imported target `GnuTLS::GnuTLS`.

## Control Flow
If the include and library cache entries are already set, the module quiets itself. On non-Windows platforms it optionally seeds hints and compile flags from pkg-config. It then finds the header and library, parses `gnutls/gnutls.h` for `GNUTLS_VERSION` or `LIBGNUTLS_VERSION`, falls back to pkg-config's version when header parsing fails, validates the result with `find_package_handle_standard_args`, and creates the imported target when successful.

## Dependencies
Dependencies are `PkgConfig` on non-Windows hosts, `FindPackageHandleStandardArgs`, and the GnuTLS development header layout.

## Integration Points
Consumers typically call `find_package(GnuTLS)` and link `GnuTLS::GnuTLS`. Older variable-based consumers still use `GNUTLS_INCLUDE_DIRS`, `GNUTLS_LIBRARIES`, and `GNUTLS_DEFINITIONS`.

## Risks
Version extraction assumes specific macros in `gnutls.h`, including a legacy pre-2.7.2 spelling. The imported target uses `INTERFACE_COMPILE_DEFINITIONS` to hold `GNUTLS_DEFINITIONS`, but pkg-config typically returns full compiler flags, so non-definition flags may not propagate with perfect fidelity.

## Test/Build Signals
Positive signals include header/library discovery, non-empty `GnuTLS_VERSION`, and a populated `GnuTLS::GnuTLS` target. Failure tends to come from partial installs where pkg-config exists but headers or libraries do not match the hinted prefix.
