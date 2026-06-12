# Research: sources/cmake/Utilities/cmcurl/lib/vtls/vtls.h

## Purpose
Defines the public generic TLS interface used by the rest of libcurl/cmcurl. This header publishes capability flags, peer metadata structures, and the main vtls API surface for configuration, connection-filter management, certificate handling, random data, pinned keys, and negotiated-session queries.

## Important APIs/data structures
- Capability flags `SSLSUPP_*` describing backend features such as CA path support, pinned keys, HTTPS proxying, TLS 1.3 ciphersuites, CA caching, curves, CRL files, and issuer certificates.
- ECH flags `CURLECH_*` and `CURLECH_ENABLED(data)` when encrypted client hello support is compiled in.
- IETF TLS version constants like `CURL_IETF_PROTO_TLS1_2` and `CURL_IETF_PROTO_TLS1_3`.
- `ssl_peer_type` and `struct ssl_peer`, which capture hostname/display name, SNI name, session-cache key, peer type, port, and transport for a TLS peer.
- Configuration/lifecycle APIs such as `Curl_ssl_easy_config_init()`, `Curl_ssl_easy_config_complete()`, `Curl_ssl_conn_config_init()`, `Curl_ssl_conn_config_cleanup()`, `Curl_ssl_conn_config_match()`, and `Curl_ssl_conn_config_update()`.
- Backend/runtime APIs such as `Curl_ssl_init()`, `Curl_ssl_cleanup()`, `Curl_ssl_random()`, `Curl_pin_peer_pubkey()`, `Curl_ssl_get_channel_binding()`, and `Curl_ssl_supports()`.
- Connection-filter APIs: `Curl_ssl_cfilter_add()`, `Curl_cf_ssl_insert_after()`, `Curl_ssl_cfilter_remove()`, and proxy variants.

## Control flow
- Higher layers use this header to initialize easy-handle TLS defaults, finalize handle settings, clone them into a connection, and then install TLS connection filters.
- Runtime interactions such as shutdown, ALPN/certinfo queries, pinned-key validation, or capability checks all route through functions declared here and implemented in `vtls.c` or backend files.
- The header itself contains no executable logic outside compile-time macros; it defines the stable API contract for the generic TLS subsystem.

## Dependencies
- Forward declarations for `connectdata`, `ssl_config_data`, `ssl_primary_config`, `Curl_cfilter`, `Curl_easy`, and `dynbuf`.
- `curl_setup.h` for feature toggles and shared platform definitions.

## Integration points
- Implemented primarily by `vtls.c`, with backend-specific behavior delegated through the backend vtable declared in `vtls_int.h`.
- `struct ssl_peer` is filled by `Curl_ssl_peer_init()` and then consumed by backend code such as Schannel for SNI and session-cache keying.
- Capability flags declared here are set by backend descriptors like `Curl_ssl_schannel`.

## Risks
- This header is the external internal contract for the vtls subsystem; adding fields or APIs without updating the implementations can break backend interop.
- Capability flags are used to gate option support, so incorrect flags in a backend descriptor can cause silent misconfiguration or late runtime errors.
- The peer structure mixes identity, display, and cache-key data; consumers must preserve its ownership and lifetime rules.

## Test/build signals
- Because this header is shared broadly, successful compilation across all enabled TLS backends is a strong signal that the generic API surface remains coherent.
- Feature macros and capability flags imply that option-coverage tests should verify backend-specific support reports match actual runtime behavior.
