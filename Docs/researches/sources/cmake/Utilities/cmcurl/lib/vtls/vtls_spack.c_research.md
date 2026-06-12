# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls_spack.c

## Purpose
This file serializes and deserializes `struct Curl_ssl_session` into a compact byte format for curl's SSL session export/import feature. It turns in-memory session cache records into portable tagged records and reconstructs them later.

## Important APIs/data structures
The exported entry points are `Curl_ssl_session_pack` and `Curl_ssl_session_unpack`.

The on-wire format is a simple TLV-like stream keyed by local tag constants:

- `CURL_SPACK_VERSION`
- `CURL_SPACK_IETF_ID`
- `CURL_SPACK_VALID_UNTIL`
- `CURL_SPACK_TICKET`
- `CURL_SPACK_ALPN`
- `CURL_SPACK_EARLYDATA`
- `CURL_SPACK_QUICTP`

Helper routines `spack_enc8/16/32/64`, `spack_dec8/16/32/64`, `spack_encstr16`, `spack_decstr16`, `spack_encdata16`, and `spack_decdata16` handle big-endian integer encoding plus bounded string/data blobs.

## Control flow
`Curl_ssl_session_pack` validates the source session, writes a format version byte first, then emits mandatory ticket, TLS version, and expiry tags. Optional ALPN, early-data, and QUIC transport parameter sections are appended only when present.

`Curl_ssl_session_unpack` first validates the version byte, allocates a zeroed `Curl_ssl_session`, then loops over the remaining tag stream until EOF. Each recognized tag fills one field of the session structure. Unknown tags are treated as hard read errors, so the format is intentionally strict rather than forward-compatible.

On any decode failure, the partially built session is destroyed through `Curl_ssl_session_destroy`, which centralizes cleanup of owned allocations.

## Dependencies
This file is compiled only when both `USE_SSL` and `USE_SSLS_EXPORT` are enabled.

It depends on:

- `urldata.h` for `Curl_easy`
- `curl_trc.h` for `CURL_TRC_SSLS`
- `vtls/vtls_scache.h` for `struct Curl_ssl_session` and cleanup helpers
- `vtls/vtls_spack.h` for its public prototype
- `curlx/strdup.h` for duplication helpers
- dynbuf helpers such as `curlx_dyn_addn`

## Integration points
This code sits between session cache state and the higher-level export/import callbacks declared in `vtls_scache.h`. Backends do not call it directly in this subset, but any session export path must feed it `struct Curl_ssl_session` instances produced by backend cache code such as the wolfSSL backend.

Because the format stores ALPN, early data, and QUIC transport parameters, it is aligned with modern TLS/HTTP3 resumption needs rather than only raw ticket bytes.

## Risks
The format uses 16-bit lengths for strings and data blobs, so oversized session blobs or QUIC transport parameters fail with `CURLE_BAD_FUNCTION_ARGUMENT`.

Unknown tags fail decoding instead of being skipped. That keeps semantics strict but makes the format brittle across future extension unless versioning changes in lockstep.

`Curl_ssl_session_unpack` allocates the session directly and populates fields incrementally. Duplicate tags are not rejected; later tags overwrite earlier values for scalar fields, while repeated heap-backed tags would leak only if cleanup helpers were bypassed elsewhere.

The file stores `valid_until` as unsigned 64-bit bytes and casts back to `curl_off_t`; portability depends on `curl_off_t` being wide enough in the target build.

## Test/build signals
The file logs pack/unpack failures with `CURL_TRC_SSLS`, which is the primary local observability signal.

There are no embedded unit tests here. Build coverage depends on `USE_SSLS_EXPORT`; non-export builds exclude the file entirely.
