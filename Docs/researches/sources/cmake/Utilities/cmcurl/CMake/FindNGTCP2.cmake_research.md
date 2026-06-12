# Research: sources/cmake/Utilities/cmcurl/CMake/FindNGTCP2.cmake

## Purpose
This module discovers ngtcp2 plus its required crypto backend and exports the pair as `CURL::ngtcp2`. It is the most specialized HTTP/3 transport dependency module in this subset.

## Important APIs/Data Structures
Important variables include `NGTCP2_INCLUDE_DIR`, `NGTCP2_LIBRARY`, `NGTCP2_USE_STATIC_LIBS`, `_ngtcp2_crypto_backend`, `NGTCP2_CRYPTO_LIBRARY`, `_ngtcp2_pc_requires`, and imported target `CURL::ngtcp2`. The crypto backend is inferred from enabled curl TLS components such as OpenSSL, GnuTLS, or wolfSSL.

## Control Flow
The script first determines which crypto backend component is active and rejects configurations with more than one candidate. It then tries pkg-config, optional upstream CMake config, and finally manual library/header discovery. In manual mode it also searches for the backend-specific crypto companion library near the located ngtcp2 library, validates both core and component results, and can clear cached partial results after a failed pkg-config attempt to allow fallback detection.

## Dependencies
It depends on `PkgConfig`, optional ngtcp2 CMake config files, `FindPackageHandleStandardArgs`, and the selected TLS backend choice elsewhere in the cmcurl configuration. The backend-specific library naming logic is central to the module.

## Integration Points
HTTP/3 support in cmcurl needs both ngtcp2 and a matching crypto shim, so this module sits at the junction between QUIC transport selection and TLS backend selection. The exported target carries both libraries in its link interface.

## Risks
Backend selection is strict: multiple enabled crypto backends trigger a fatal configuration error. This module is sensitive to cross-file configuration state because it infers behavior from active TLS components, and partial package discoveries can produce confusing environments without the explicit cache-reset fallback logic.

## Test/Build Signals
Successful configuration yields `NGTCP2_FOUND` and a usable `CURL::ngtcp2` target. Failures typically occur early and explicitly, either due to ambiguous crypto backend selection or missing backend companion libraries.
