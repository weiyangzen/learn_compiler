# Research: sources/cmake/Utilities/cmcurl/lib/vquic/vquic-tls.h

## Purpose
This header defines the shared QUIC-TLS abstraction used by curl's HTTP/3 backends. It provides the common TLS context wrapper and the function/callback contracts that `curl_ngtcp2.c` and `curl_quiche.c` rely on.

## Important APIs and data structures
- `struct curl_tls_ctx`: tagged by compile-time backend selection and wrapping exactly one of `ossl_ctx`, `gtls_ctx`, or `wssl_ctx`.
- Callback typedefs:
  - `Curl_vquic_tls_ctx_setup`: early backend-specific TLS customization hook.
  - `Curl_vquic_session_reuse_cb`: session-reuse hook that can also opt into early data.
- Function declarations:
  - `Curl_vquic_tls_init()`
  - `Curl_vquic_tls_cleanup()`
  - `Curl_vquic_tls_before_recv()`
  - `Curl_vquic_tls_verify_peer()`
  - `Curl_vquic_tls_get_ssl_info()`
  - `Curl_vquic_report_handshake()`

## Control flow
This header is declarative, but it defines the lifecycle expected by the QUIC backends: initialize TLS before transport setup completes, optionally configure or reuse sessions, prepare trust stores before receive, verify the peer after handshake, and expose TLS internals when curl queries connection metadata.

## Dependencies
- Gated by `USE_HTTP3` and one supported TLS backend macro.
- Includes `bufq.h`, `vtls/vtls.h`, `vtls/vtls_int.h`, and backend-specific TLS headers.
- Depends on forward-declared `ssl_peer`, `Curl_ssl_session`, and `curl_tlssessioninfo` types.

## Integration points
- Shared between the ngtcp2 and quiche backends.
- Bridges vquic transport code with curl's existing TLS backend implementations and session cache layer.
- Provides the type-safe callback surface used for backend-specific QUIC/TLS setup and session reuse.

## Risks
- The `struct curl_tls_ctx` layout changes with compile-time backend choice, so any consumer assuming a stable shape across builds would be wrong.
- Since the header exposes callback contracts for session reuse and early data, mismatched expectations between transport backends and TLS backends can become compile-clean but runtime-broken.

## Test/build signals
- Successful compilation with each supported TLS backend is the main build signal.
- The header's most meaningful runtime validation comes indirectly from backend connection setup, peer verification, and SSL info query paths.
