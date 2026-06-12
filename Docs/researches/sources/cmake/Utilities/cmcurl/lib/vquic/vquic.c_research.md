# Research: sources/cmake/Utilities/cmcurl/lib/vquic/vquic.c

## Purpose
This file provides shared QUIC transport utilities and backend dispatch for curl's HTTP/3 support. It implements generic UDP packet send/receive buffering, GSO/GRO handling, qlog file creation, HTTP/3 eligibility checks, backend selection between ngtcp2 and quiche, and custom allocator adapters for ngtcp2/nghttp3.

## Important APIs and data structures
- `struct cf_quic_ctx` from `vquic_int.h` is the transport state manipulated here.
- Initialization/version APIs: `Curl_vquic_init()`, `Curl_quic_ver()`, `vquic_ctx_init()`, `vquic_ctx_free()`, `vquic_ctx_set_time()`, `vquic_ctx_update_time()`.
- Send/flush helpers: `vquic_send()`, `vquic_send_tail_split()`, `vquic_flush()`.
- Receive helpers: `vquic_recv_packets()` plus platform-specific implementations built on `recvmmsg`, `recvmsg`, or `recvfrom`.
- Higher-level integration: `Curl_qlogdir()`, `Curl_cf_quic_create()`, `Curl_conn_may_http3()`, `vquic_h3_err_str()`, `Curl_ngtcp2_mem()`, `Curl_nghttp3_mem()`.

## Control flow
Backends call `vquic_ctx_init()` to prepare the shared send buffer, GSO defaults, debug blocking injection, and timestamps. During egress, backend-specific packet assemblers push bytes into `cf_quic_ctx.sendbuf`; `vquic_flush()` repeatedly peeks buffered bytes, chooses the effective segment size, and sends them through `vquic_send_packets()`, which uses `sendmsg()` or fallback writes and tracks successful I/O timing. `vquic_send_tail_split()` supports the PMTUD case where the tail packet must use a different GSO size than the buffered prefix.

Ingress is centralized in `vquic_recv_packets()`, which selects the best available platform receive strategy. Each receive path batches UDP datagrams where possible, derives GRO segment size if present, invokes a backend-provided packet callback, and updates first-byte/last-I/O timestamps. `Curl_cf_quic_create()` is the backend factory: when HTTP/3 is enabled it selects `Curl_cf_ngtcp2_create()` or `Curl_cf_quiche_create()` at compile time. `Curl_conn_may_http3()` validates that the request is HTTPS over a supported transport and not going through unsupported proxy modes.

## Dependencies
- Internal curl utilities for buffers, tracing, file opening, dynamic strings, socket/connection metadata, error formatting, random bytes, and progress timing.
- Platform socket APIs, optionally including UDP segmentation/reassembly support.
- Backend interfaces from `curl_ngtcp2.h` and `curl_quiche.h`.
- Optional ngtcp2/nghttp3 allocator structs when those libraries are enabled.

## Integration points
- Shared by both HTTP/3 backends as the common UDP transport substrate.
- Exposes the backend-agnostic QUIC factory `Curl_cf_quic_create()`.
- Supplies qlog filenames to backend-specific tracing code.
- Exposes `vquic_h3_err_str()` for user-facing diagnostics in both stream implementations.

## Risks
- The send/receive code is heavily platform-conditional; differences in `sendmsg`, `recvmmsg`, UDP GSO/GRO, and error codes can produce platform-only bugs.
- Partial-send and PMTUD handling rely on careful `sendbuf` bookkeeping; mistakes can duplicate, drop, or mis-segment packets.
- `vquic_recv_packets()` updates first-byte tracking whenever the callback succeeds, so backend callbacks must return accurate error codes to avoid skewed timing/health signals.

## Test/build signals
- Compiled only when HTTP/3 support is enabled; otherwise it falls back to `CURLE_NOT_BUILT_IN`.
- Build signals include platform feature macros such as `HAVE_SENDMSG`, `HAVE_SENDMMSG`, `UDP_SEGMENT`, and `UDP_GRO`.
- Runtime signals include qlog creation, verbose transport traces, refusal detection during connect, and successful packet batching across supported OS paths.
