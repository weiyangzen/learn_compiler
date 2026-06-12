# Research: sources/cmake/Utilities/cmcurl/CMake/FindMbedTLS.cmake

## Purpose
This module finds the multi-library MbedTLS stack and exports it as `CURL::mbedtls`. It handles pkg-config, upstream CMake configs, manual fallback, static naming differences, and the MbedTLS 4 `tfpsacrypto` transition.

## Important APIs/Data Structures
Inputs are `MBEDTLS_INCLUDE_DIR`, `MBEDTLS_LIBRARY`, `MBEDX509_LIBRARY`, `MBEDCRYPTO_LIBRARY`, and `MBEDTLS_USE_STATIC_LIBS`, with deprecation handling for `MBEDTLS_INCLUDE_DIRS`. Outputs are `MBEDTLS_FOUND`, `MBEDTLS_VERSION`, `_mbedtls_*` variables, and `CURL::mbedtls`.

## Control Flow
The module first normalizes deprecated variable names, then probes pkg-config, then optional CMake config, then manual discovery of all three required libraries. Manual mode parses `mbedtls/build_info.h` for the version string. When using upstream CMake config it switches the crypto target name for MbedTLS 4 and later. A successful find exports an interface target with all required libraries in order.

## Dependencies
It depends on `PkgConfig`, optional `MbedTLSConfig.cmake`, `FindPackageHandleStandardArgs`, and the host MbedTLS development installation. Static mode changes candidate library names.

## Integration Points
cmcurl’s TLS backend selection can consume `CURL::mbedtls` without caring about how the stack was discovered. The imported target also carries pkg-config module metadata useful for packaging.

## Risks
This module has several compatibility branches, especially around the crypto library rename in newer MbedTLS versions. Incorrect target selection or incomplete manual discovery would break TLS linkage even if some libraries are present.

## Test/Build Signals
Configure-time messages indicate whether pkg-config, CMake config, or manual detection was used and which version was found. A true `MBEDTLS_FOUND` and a defined `CURL::mbedtls` are the key signals.
