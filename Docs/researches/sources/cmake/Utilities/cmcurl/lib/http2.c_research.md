# Research: sources/cmake/Utilities/cmcurl/lib/http2.c

## Purpose
`http2.c` is the core HTTP/2 transport implementation built on nghttp2. It owns the HTTP/2 connection filter, per-stream state, stream/window management, upgrade and prior-knowledge switching, request/response framing, and push-header accessors.

## Important APIs/Data Structures
- `struct cf_h2_ctx`: per-connection HTTP/2 state. It owns the nghttp2 session, input/output `bufq`s, a shared buffer pool, scratch storage, stream hash, connection-level flow-control settings, GOAWAY tracking, negotiated limits, and connection flags.
- `struct h2_stream_ctx`: per-transfer/per-stream state keyed by `data->mid`. It tracks request buffering, embedded `h1_req_parser`, response trailers, status/error state, local flow-control window, stream ID, push header capture, and stream closure flags.
- `Curl_http2_ver()`: reports the linked nghttp2 version string.
- `Curl_http2_request_upgrade()`: creates the HTTP/1.1 upgrade request headers needed for opportunistic h2 switching.
- `Curl_http2_may_switch()`, `Curl_http2_switch()`, `Curl_http2_switch_at()`, `Curl_http2_upgrade()`: entry points for prior-knowledge, filter insertion, and 101/upgrade transitions.
- `Curl_h2_http_1_1_error()`: recognizes the HTTP/2 `HTTP_1_1_REQUIRED` stream error.
- `Curl_nghttp2_malloc/free/calloc/realloc()`: allocator shims passed into nghttp2.
- `Curl_cft_nghttp2`: the connection-filter vtable exposing this implementation to the rest of libcurl.

## Control Flow
- Initialization starts with `cf_h2_ctx_init()`, which sizes shared queues/buffer pools and initializes the stream hash. `http2_cfilter_add()` or `http2_cfilter_insert_after()` allocate this context and attach the filter to a connection chain.
- Each transfer gets an `h2_stream_ctx` on demand through `http2_data_setup()`. Streams are stored in `ctx->streams` under `data->mid`, not under the nghttp2 stream ID, which decouples libcurl transfer identity from protocol identity until submission.
- Request creation uses the embedded `h1_req_parser` plus other request metadata to translate a transfer into nghttp2 headers and upload state. The inspected subset shows the parser allocation and request-upgrade path, while the larger file handles callbacks and submission.
- Network ingress is buffered into `ctx->inbufq`; `h2_process_pending_input()` feeds it to `nghttp2_session_mem_recv()` until drained, then decides whether the connection can still accept new requests after GOAWAY or stream-ID exhaustion.
- Network egress is staged in `ctx->outbufq`; `nw_out_flush()` pushes buffered frames through the next filter and tracks EAGAIN via `nw_out_blocked`.
- Flow control is explicit. `cf_h2_update_local_win()` computes a desired receive window from libcurl rate limits and pause state, then calls nghttp2 window APIs rather than relying on auto updates.
- Stream teardown runs through `http2_data_done()` for local abort/reset behavior and `http2_handle_stream_close()` for final response/trailer/error mapping. Refused streams trigger connection retirement and a retry signal; clean closes before full headers are treated as errors.
- Protocol transitions are handled in dedicated helpers:
  - `Curl_http2_may_switch()` gates prior-knowledge use and disables it when talking to an HTTP proxy.
  - `Curl_http2_switch()` adds an h2 filter at the connection root and immediately connects it.
  - `Curl_http2_switch_at()` inserts h2 after an existing filter.
  - `Curl_http2_upgrade()` installs h2 after an HTTP/1.1 101 path, pushes already received post-upgrade bytes into `inbufq`, flips request header bookkeeping, and reconnects the filter chain.

## Dependencies
- Requires `USE_NGHTTP2` and the external nghttp2 headers/library.
- Pulls in a wide set of internal libcurl subsystems: request parsing (`http1.h`), connection filters (`cfilters.h`), send/recv buffering (`bufq.h`, `bufref.h`), connection management (`connect.h`, `url.h`, `transfer.h`), progress/rate limiting, header storage, tracing, and multi-interface concurrency limits.
- Uses the internal URL and HTTP request layers for translating request state into protocol headers.

## Integration Points
- Exposed as `Curl_cft_nghttp2`, so the rest of the transport stack treats HTTP/2 as a pluggable connection filter.
- Interacts with connection reuse and retry logic by calling `connclose()` and by marking `data->state.refused_stream`.
- Cooperates with the HTTP/1 parser for upgrade/request translation and with header/trailer writers for response delivery to clients.
- Tied into ALPN and proxy logic indirectly: HTTP proxy code chooses whether to install HTTP/2 proxy subfilters, and upgrade code bridges from HTTP/1.1 to h2.

## Risks
- This file is state-dense. There are separate connection-level and stream-level buffers, flags, and window counters, so subtle lifetime or sequencing bugs are plausible.
- Flow-control behavior is intentionally manual. Any mismatch between libcurl throttling, nghttp2's effective windows, and buffered data can deadlock or over-buffer.
- Upgrade handling copies leftover HTTP/2 bytes from the 101 response into `inbufq`; partial-copy failure is treated as a hard protocol error.
- Behavior is highly feature-conditional (`USE_NGHTTP2`, nghttp2 version branches, push support, local-window API availability), so configuration-specific regressions are a real risk.

## Test/Build Signals
- Hard build gate: compilation requires HTTP enabled plus `USE_NGHTTP2`; an explicit `#error` rejects nghttp2 versions older than `0x010c00`.
- Multiple branches depend on nghttp2 feature levels, especially local-window-size control and RFC 9113 whitespace validation toggles.
- The file contains compatibility stubs in the no-nghttp2 branch so unresolved symbols do not leak into non-HTTP/2 builds.
- Good validation signals for this module are ALPN negotiation, upgrade success, stream retry on `REFUSED_STREAM`, trailer delivery, and rate-limit-aware flow-control behavior.
