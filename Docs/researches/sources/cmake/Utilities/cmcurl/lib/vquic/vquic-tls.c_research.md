# Research: sources/cmake/Utilities/cmcurl/lib/vquic/vquic-tls.c

## Purpose
This file centralizes QUIC-specific TLS lifecycle management across curl's HTTP/3 backends. It abstracts backend-specific TLS initialization, cleanup, certificate verification, trust-store setup before receive, session info export, and handshake reporting so ngtcp2 and quiche can share one transport-TLS adapter layer.

## Important APIs and data structures
- `struct curl_tls_ctx` is defined in the companion header and holds exactly one backend-specific TLS context (`ossl`, `gtls`, or `wssl`).
- `Curl_vquic_tls_init()`: initializes the TLS context for QUIC use, including peer metadata setup and backend-specific context creation.
- `Curl_vquic_tls_cleanup()`: frees backend-specific TLS objects and zeroes the wrapper.
- `Curl_vquic_tls_before_recv()`: lazily ensures trust/X.509 stores are configured before inbound processing.
- `Curl_vquic_tls_verify_peer()`: runs certificate and host/pinned-key verification after the QUIC handshake.
- `Curl_vquic_tls_get_ssl_info()` and `Curl_vquic_report_handshake()` expose TLS internals and handshake telemetry back to curl.

## Control flow
Backends call `Curl_vquic_tls_init()` during connection setup, passing ALPN preferences, optional setup callbacks, and optional session-reuse hooks. The function derives a backend identification string, initializes `ssl_peer`, and dispatches to the active TLS backend's `*_ctx_init()` helper. During packet ingress, callers invoke `Curl_vquic_tls_before_recv()` so certificate stores are configured before libraries consume peer handshake material. After transport handshake completion, `Curl_vquic_tls_verify_peer()` checks the certificate and hostname/IP expectations, and on failure clears any cached sessions tied to the peer. Query paths can later call `Curl_vquic_tls_get_ssl_info()` to surface `SSL *`, `SSL_CTX *`, GnuTLS session pointers, or wolfSSL equivalents.

## Dependencies
- Build-time dependency on one of `USE_OPENSSL`, `USE_GNUTLS`, or `USE_WOLFSSL`.
- Uses curl TLS backend helpers from `vtls/openssl.h`, `vtls/gtls.h`, `vtls/wolfssl.h`, session cache APIs, and generic `vtls.h`.
- Consumed by both `curl_ngtcp2.c` and `curl_quiche.c`.

## Integration points
- Serves as the common TLS bridge for QUIC backends in `lib/vquic`.
- Accepts backend-provided setup/session-reuse callbacks, so transport implementations can inject QUIC-library-specific TLS configuration or early-data policy.
- On verification failure, coordinates with curl's shared session cache through `Curl_ssl_scache_remove_all()`.

## Risks
- Behavior diverges significantly per backend, especially around trust setup and peer verification; regressions may appear in only one TLS provider.
- Cleanup manually frees backend objects and then zeroes the wrapper, so ownership assumptions must stay aligned with callers such as quiche, which may take over the `SSL *`.
- Peer verification timing is intentionally post-handshake for QUIC; code assuming classic pre-connect verification semantics could mis-handle errors.

## Test/build signals
- Compiled only when `USE_HTTP3` and one supported TLS backend are enabled.
- Backend-specific verification and trust-setup branches provide natural coverage points for integration testing.
- No standalone test harness is present here; successful HTTP/3 handshakes plus correct certificate failure behavior are the main runtime signals.
