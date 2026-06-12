# Research: sources/cmake/Utilities/cmcurl/lib/vquic/vquic_int.h

## Purpose
This header collects shared internal definitions for curl's QUIC/HTTP/3 transport layer. It defines the common transport context, standard HTTP/3 error codes, stream lookup helpers, and the internal send/receive function contracts used by both ngtcp2 and quiche backends.

## Important APIs and data structures
- `typedef enum vquic_h3_error`: curl-local names for RFC 9114 HTTP/3 application error codes.
- `struct cf_quic_ctx`: backend-independent transport state with UDP socket info, send buffer, timestamps, GSO split metadata, and debug write-block simulation controls.
- `H3_STREAM_CTX(ctx, data)`: helper macro resolving a transfer's stream context from the per-connection stream hash.
- Transport APIs:
  - `vquic_ctx_init()`, `vquic_ctx_free()`
  - `vquic_ctx_set_time()`, `vquic_ctx_update_time()`
  - `vquic_send_blocked_pkts()`, `vquic_send()`, `vquic_send_tail_split()`, `vquic_flush()`
  - `vquic_recv_packets()`
- Callback type `vquic_recv_pkts_cb` defines the contract for backend packet parsers.
- Optional allocator accessors: `Curl_ngtcp2_mem()` and `Curl_nghttp3_mem()`.

## Control flow
This header has no runtime logic, but it defines the layering contract used throughout the implementation files. Backends own protocol-specific state and packet parsing, while `cf_quic_ctx` and the `vquic_*` helpers handle generic socket buffering, timestamping, and packet segmentation. Backend receive loops pass a `vquic_recv_pkts_cb` into `vquic_recv_packets()`, which in turn feeds parsed datagrams back into the backend's QUIC library.

## Dependencies
- Enabled only under `USE_HTTP3`.
- Depends on `bufq.h` for the shared send buffer.
- Allocator declarations are conditional on `USE_NGTCP2` and `USE_NGHTTP3`.

## Integration points
- Included by `curl_ngtcp2.c`, `curl_quiche.c`, and `vquic.c`.
- Provides the common transport state shape both backends embed as their first shared QUIC layer.
- The error-code enum feeds diagnostics such as `vquic_h3_err_str()` and reset handling in both backends.

## Risks
- The header declares `vquic_push_blocked_pkt()` and `vquic_send_blocked_pkts()` even though the shared implementation in the examined subset centers on `sendbuf`; any divergence between declarations and actual usage elsewhere could indicate stale or split transport behavior.
- `H3_STREAM_CTX` assumes the backend maintains a `streams` hash keyed by `data->mid`; misuse of that convention would silently break stream lookup.

## Test/build signals
- Successful compilation requires consistent definitions across all HTTP/3 backends.
- The mix of transport helpers, error enums, and allocator hooks makes this header a strong compile-time integration point even though it contains no direct tests.
