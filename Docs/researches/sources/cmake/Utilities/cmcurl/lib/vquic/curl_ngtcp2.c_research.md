# Research: sources/cmake/Utilities/cmcurl/lib/vquic/curl_ngtcp2.c

## Purpose
This file implements curl's ngtcp2/nghttp3-based HTTP/3 connection filter. It owns QUIC connection establishment, HTTP/3 stream lifecycle, TLS/ALPN setup, ingress and egress packet processing, request translation from HTTP/1-style buffers into HTTP/3 headers, and shutdown behavior for the ngtcp2 backend.

## Important APIs and data structures
- `struct cf_ngtcp2_ctx`: per-connection state combining `cf_quic_ctx`, TLS state, ngtcp2/nghttp3 handles, stream hash, transport settings, timers, early-data bookkeeping, and shutdown flags.
- `struct h3_stream_ctx`: per-transfer stream state with stream id, send buffer, request parser, receive window counters, status/error tracking, and flags for close/reset/flow-control state.
- Entry points: `Curl_ngtcp2_ver()`, `Curl_cf_ngtcp2_create()`.
- Core internal APIs: `cf_ngtcp2_connect()`, `cf_ngtcp2_send()`, `cf_ngtcp2_recv()`, `cf_ngtcp2_shutdown()`, `cf_ngtcp2_query()`, `cf_ngtcp2_adjust_pollset()`.
- ngtcp2/nghttp3 callbacks wire protocol events back into curl: handshake completion, stream data receive, ACK accounting, window extension, header/data delivery, stop-sending, reset, and connection-id generation.

## Control flow
`Curl_cf_ngtcp2_create()` allocates `cf_ngtcp2_ctx`, attaches the HTTP/3 filter, and chains a UDP transport filter underneath. `cf_ngtcp2_connect()` first brings up the UDP layer, optionally delays for HTTPS RR, then `cf_connect_start()` creates CIDs, opens qlog output, initializes QUIC transport settings, creates the ngtcp2 connection, and initializes QUIC-aware TLS through `Curl_vquic_tls_init()`. During the handshake, ingress packets are processed by `cf_progress_ingress()`, egress packets by `cf_progress_egress()`, and timer management by `check_and_set_expiry()`. Handshake completion arrives through `cf_ngtcp2_handshake_completed()`, which records timing, reports TLS details, verifies the peer certificate, and finalizes early-data state.

For data transfer, `cf_ngtcp2_send()` opens a stream lazily with `h3_stream_open()` once enough request bytes have been parsed into an HTTP request. Headers are converted via `Curl_http_req_to_h2()` and submitted through `nghttp3_conn_submit_request()`. Request body bytes are staged in `h3_stream_ctx.sendbuf` and surfaced to nghttp3 through `cb_h3_read_req_body()`. Incoming QUIC packets are parsed by `cf_ngtcp2_recv_pkts()`, routed into nghttp3, and finally emitted to curl through `cb_h3_recv_header()` and `cb_h3_recv_data()`. Stream completion and error cases are normalized by `recv_closed_stream()` and `h3_data_done()`.

## Dependencies
- Internal curl layers: connection filters, UDP socket filter, multiplexing, HTTP/1 request parsing, dynamic headers, buffers, timing, retry/progress, TLS session cache, and DNS HTTPS-RR checks.
- External protocol libraries: `ngtcp2`, `nghttp3`, plus one QUIC-capable TLS backend selected at compile time: OpenSSL variants, GnuTLS, or wolfSSL.
- Shared vquic helpers: `vquic_ctx_*`, `vquic_send*`, `vquic_recv_packets()`, `Curl_vquic_tls_*`, `Curl_qlogdir()`, `vquic_h3_err_str()`.

## Integration points
- Exposes `Curl_cft_http3`, the HTTP/3 `Curl_cftype` used by the connection-filter stack.
- Relies on `Curl_vquic_tls_init()` callbacks for backend-specific TLS configuration and session-reuse/0-RTT policy.
- Uses `Curl_multi_mark_dirty()` to wake transfers when flow-control or protocol events make progress possible.
- Updates connection metadata through `CF_CTRL_CONN_INFO_UPDATE`, `CF_QUERY_*`, and `Curl_conn_set_multiplex()`.
- QLOG support integrates with the `QLOGDIR` environment variable via `Curl_qlogdir()`.

## Risks
- The file is callback-heavy; incorrect state transitions between ngtcp2 and nghttp3 can leave streams blocked, closed twice, or marked dirty at the wrong time.
- Early-data handling is backend-specific and partially conditional on session cache contents; mis-synchronization could cause replay-sensitive behavior or skipped byte accounting.
- Flow-control logic manually tracks receive window growth and buffered upload ACK state; off-by-one or stale bookkeeping could stall uploads/downloads or over-acknowledge data.
- The implementation depends on many version-specific `#ifdef` branches for ngtcp2/nghttp3/TLS APIs, which increases upgrade risk.

## Test/build signals
- Compiled only when `!CURL_DISABLE_HTTP && USE_NGTCP2 && USE_NGHTTP3`.
- Additional compile-time branches cover `USE_OPENSSL`, `USE_GNUTLS`, `USE_WOLFSSL`, `OPENSSL_QUIC_API2`, and several ngtcp2/nghttp3 version feature macros.
- Debug hooks exist for `DEBUG_NGTCP2`, verbose tracing, qlog writing, and simulated early-data/session-cache paths, which are useful signals for build validation even though no direct tests are defined in this file.
