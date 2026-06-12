# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls_spack.h

## Purpose
This header exposes the public packing API for curl SSL session export/import support. It is a narrow declaration layer for converting `Curl_ssl_session` objects to and from serialized buffers.

## Important APIs/data structures
The header declares two functions:

- `Curl_ssl_session_pack`
- `Curl_ssl_session_unpack`

It forward-declares `struct dynbuf` and `struct Curl_ssl_session`, which keeps callers decoupled from the full dynbuf and cache implementation details.

## Control flow
The interface implies a two-stage flow:

1. A caller obtains a populated `Curl_ssl_session` from the TLS cache/export path and passes it to `Curl_ssl_session_pack` along with an output `dynbuf`.
2. A caller receiving serialized bytes passes them to `Curl_ssl_session_unpack`, which reconstructs a heap-owned `Curl_ssl_session` suitable for later import into the cache.

Actual encoding rules live in `vtls_spack.c`; this header intentionally keeps the contract minimal.

## Dependencies
It includes `curl_setup.h` for common curl types and is compiled only when both `USE_SSL` and `USE_SSLS_EXPORT` are defined.

The prototypes reference `struct Curl_easy`, `struct dynbuf`, and `struct Curl_ssl_session`, so consumers need surrounding vtls and transfer context.

## Integration points
This header is tied directly to the session cache contract in `vtls_scache.h`. It is part of the export/import path rather than live handshake logic.

Any backend that serializes resumable session state indirectly depends on these declarations once session export is enabled.

## Risks
Because the header forward-declares rather than defines the structures it uses, mismatches between this declaration layer and the actual `Curl_ssl_session` layout in `vtls_scache.h` would only surface at compile or runtime integration time.

The compile guard means export-support callers must be conditionally compiled as well. Unconditional use in non-export builds would fail.

## Test/build signals
The build signal is entirely macro-driven: the API exists only with `USE_SSL` and `USE_SSLS_EXPORT`.

There is no implementation detail or embedded test coverage in the header itself; correctness depends on `vtls_spack.c` and whichever higher-level export path invokes it.
