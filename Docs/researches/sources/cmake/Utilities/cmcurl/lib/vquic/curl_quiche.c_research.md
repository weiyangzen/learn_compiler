# Research: sources/cmake/Utilities/cmcurl/lib/vquic/curl_quiche.c

## Purpose
This file implements curl's quiche-based HTTP/3 connection filter. It provides an alternative backend to ngtcp2, handling QUIC connection setup, TLS integration, HTTP/3 stream creation, packet ingress/egress, header/body translation, and connection/stream shutdown for quiche builds.

## Important APIs and data structures
- `struct cf_quiche_ctx`: backend connection state containing shared QUIC transport state, TLS peer/context, quiche connection/config objects, HTTP/3 config/connection objects, stream hash, temporary header/body buffers, timers, and shutdown flags.
- `struct h3_stream_ctx`: per-transfer state with stream id, request parser, HTTP status/error fields, flow-control flags, and response progress markers.
- Public entry points: `Curl_quiche_ver()`, `Curl_cf_quiche_create()`.
- Core internal APIs: `cf_quiche_connect()`, `cf_quiche_send()`, `cf_quiche_recv()`, `cf_quiche_shutdown()`, `cf_quiche_query()`, `cf_quiche_adjust_pollset()`.
- Event helpers: `cf_process_ingress()`, `cf_flush_egress()`, `cf_poll_events()`, `cf_quiche_process_ev()`, `cf_quiche_send_body()`, `h3_open_stream()`.

## Control flow
`Curl_cf_quiche_create()` allocates context, creates the HTTP/3 filter, and chains a UDP filter. `cf_quiche_connect()` first ensures the UDP layer is connected, can defer on HTTPS RR, then calls `cf_quiche_ctx_open()` to initialize shared QUIC transport state, create the quiche config, configure transport windows, initialize QUIC TLS, generate a source connection id, and build `quiche_conn_new_with_tls()`. Initial packets are emitted via `cf_flush_egress()`.

Once the connection is active, `cf_process_ingress()` receives UDP packets through `vquic_recv_packets()`, feeds them to `quiche_conn_recv()`, resumes blocked streams if ingress opened flow-control windows, and drains HTTP/3 events from `quiche_h3_conn_poll()`. Each event is dispatched to the correct transfer by stream id and converted into curl-facing header/body callbacks. `cf_quiche_send()` lazily opens streams through `h3_open_stream()`, which parses the HTTP/1-style request, converts it to HTTP/3 headers, submits it with `quiche_h3_send_request()`, and optionally pushes request body bytes with `cf_quiche_send_body()`. `cf_quiche_recv()` checks for accumulated transfer errors, stream close/reset, or draining-state errors, then flushes any pending egress.

## Dependencies
- Internal curl facilities: buffer queues, HTTP request parsing, header conversion, multiplexing, UDP socket filter, tracing, progress/timer APIs, retry/refused-stream handling, TLS wrapper helpers, and vquic transport primitives.
- External libraries: `quiche` and OpenSSL.
- Shared vquic helpers from `vquic.c`, `vquic.h`, `vquic_int.h`, and `vquic-tls.c`.

## Integration points
- Exposes `Curl_cft_http3` as the quiche-backed implementation of the HTTP/3 connection-filter type.
- Uses `Curl_vquic_tls_init()` and `Curl_vquic_tls_verify_peer()` for TLS lifecycle but hands the live OpenSSL `SSL *` into `quiche_conn_new_with_tls()`.
- Integrates with curl's multiplexed multi API by visiting all active streams and marking corresponding transfers dirty when protocol events change send/receive readiness.
- Supports qlog output through `Curl_qlogdir()` when quiche exposes `quiche_conn_set_qlog_fd()`.

## Risks
- quiche event polling is distributed across active transfers by scanning the stream hash; mismatches between stream ids and `Curl_easy` ownership could misroute events.
- This backend tracks less explicit HTTP/3 flow-control state than the ngtcp2 implementation and relies on quiche's writability signals; backend API changes could produce subtle stalls.
- TLS verification failure is inferred partly from OpenSSL verification state after `QUICHE_ERR_TLS_FAIL`, which couples correctness to quiche/OpenSSL integration details.
- The file has backend-specific assumptions such as OpenSSL-only support and Windows qlog limitations.

## Test/build signals
- Compiled only when `!CURL_DISABLE_HTTP && USE_QUICHE`.
- Depends on successful linkage against quiche and OpenSSL.
- Contains debug logging guarded by `DEBUG_QUICHE` and extensive `CURL_TRC_CF` instrumentation, which are useful runtime validation signals.
- No standalone tests are embedded here; confidence comes from successful HTTP/3 handshake, stream open/send/recv, timeout, and shutdown paths in integration builds.
