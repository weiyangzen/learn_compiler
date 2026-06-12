# Research: sources/cmake/Utilities/cmcurl/lib/vtls/schannel_int.h

## Purpose
Provides Schannel-internal data structures and helper declarations shared across `schannel.c` and `schannel_verify.c`. It encapsulates per-connection backend state, credential/context wrappers, certificate-store cache metadata, and compatibility definitions for newer Schannel credential APIs.

## Important APIs/data structures
- Compatibility definitions for `SCH_CREDENTIALS`, `TLS_PARAMETERS`, and `CRYPTO_SETTINGS` when the local SDK does not provide them. These enable newer credential acquisition paths, especially TLS 1.3-capable flows.
- `struct Curl_schannel_cred`: wraps a Schannel credential handle, associated SNI hostname, client certificate store, and manual reference count.
- `struct Curl_schannel_ctxt`: wraps the SSPI context handle used by an active TLS connection.
- `struct sbuffer`: simple buffer descriptor with allocated length, current offset, and raw byte pointer.
- `struct schannel_ssl_backend_data`: master per-connection Schannel state with encrypt/decrypt buffers, credential/context pointers, stream sizes, SSPI flags, receive error latching, renegotiation bookkeeping, and a set of bitflags for shutdown, ALPN, and validation mode.
- `struct schannel_cert_share`: metadata for the CA-store cache stored in the multi handle, including CA blob digest or CA file path and creation time.
- `struct num_ip_data`: compact structure used during hostname verification to compare numeric IP SAN entries.
- `HCERTSTORE Curl_schannel_get_cached_cert_store(...)` and `bool Curl_schannel_set_cached_cert_store(...)`: shared-cache helper declarations.

## Control flow
- `schannel.c` allocates and mutates `struct schannel_ssl_backend_data` for each SSL filter instance.
- `schannel_verify.c` depends on `struct num_ip_data` and backend access through the `BACKEND` macro to inspect the negotiated certificate.
- Credential acquisition logic switches between legacy and newer SSPI credential structures based on SDK availability and runtime OS checks.
- CA-store caching helpers declared here are implemented in `schannel.c` and used by certificate verification when manual CA bundle validation is active.

## Dependencies
- `vtls/vtls.h` for shared TLS constants and config structures.
- `curl_sha256.h` for digest sizing used by `schannel_cert_share`.
- Windows certificate, SSPI, and socket-related types pulled transitively by `curl_setup.h` and Schannel-enabled builds.

## Integration points
- Shared by both Schannel implementation files, making it the internal schema contract for backend state.
- The cache helper declarations connect Schannel verification to `multi->proto_hash` reuse logic implemented in `schannel.c`.
- The structures here are indirectly sized into `Curl_ssl_schannel.sizeof_ssl_backend_data`, so generic vtls allocation in `vtls.c` depends on them remaining coherent.

## Risks
- This header duplicates newer SDK types conditionally; divergence from the real Windows definitions would create subtle ABI or behavior bugs.
- Reference counting in `struct Curl_schannel_cred` is manual and cross-file, so misuse can leak credential handles or free them too early.
- The bit-packed backend state is dense; incorrect flag sequencing across recv/send/renegotiation paths can be hard to diagnose.

## Test/build signals
- Presence of multiple SDK compatibility blocks indicates this header is a key portability layer for old MSVC and mingw environments.
- Successful compilation against both old and new Windows SDKs is a meaningful build signal because many type and macro fallbacks are exercised here.
