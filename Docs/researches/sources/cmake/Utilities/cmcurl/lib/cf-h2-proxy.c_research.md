# Research: sources/cmake/Utilities/cmcurl/lib/cf-h2-proxy.c

## Purpose
This file implements an HTTP/2 CONNECT proxy tunnel using nghttp2 and curl's connection-filter framework. It manages an HTTP/2 session to the proxy, submits a CONNECT stream, buffers tunneled payload in both directions, and exposes the resulting stream as a byte transport once established.

## Important APIs/Data Structures
- `struct tunnel_stream` stores CONNECT-stream-specific state: response object, recv/send `bufq`s, authority string, stream ID, and close/reset flags.
- `struct cf_h2_proxy_ctx` stores the nghttp2 session, network input/output queues, tunnel stream, GOAWAY bookkeeping, and temporary call-context linkage.
- `Curl_cft_h2_proxy` is the filter type, and `Curl_cf_h2_proxy_insert_after` is the insertion API.
- Key callbacks and helpers include `on_session_send`, `proxy_h2_on_frame_recv`, `proxy_h2_on_header`, `tunnel_send_callback`, `tunnel_recv_callback`, `proxy_h2_submit`, `submit_CONNECT`, `H2_CONNECT`, `proxy_h2_progress_ingress`, and `proxy_h2_progress_egress`.

## Control Flow
Connection begins by connecting the lower filter chain, then lazily initializing an nghttp2 client session with custom callbacks and large flow-control windows. `H2_CONNECT` runs a smaller state machine: submit CONNECT on a new stream, pump ingress/egress until a final response arrives, inspect the response for success or proxy-auth retry, and either reinitialize or mark the tunnel established. Once established, `cf_h2_proxy_send` buffers application bytes into `tunnel.sendbuf`, resumes the nghttp2 data provider when needed, and drives ingress/egress progress; `cf_h2_proxy_recv` drains `tunnel.recvbuf`, refills it from session input, and sends WINDOW_UPDATE consumption back to nghttp2. Session shutdown optionally sends GOAWAY and continues processing until nghttp2 no longer wants read/write or the connection closes.

## Dependencies
- Requires `USE_NGHTTP2` plus HTTP and proxy support.
- Depends on `nghttp2`, curl's HTTP/2 helpers, `bufq`, dynamic header structures, connection-filter APIs, and proxy request generation helpers.
- Uses `Curl_http_proxy_create_CONNECT`, `Curl_http_req_to_h2`, and `Curl_http_input_auth` to stay aligned with curl's HTTP request/authentication machinery.

## Integration Points
- Acts as a transport-like filter above a lower connection to an HTTP/2-capable proxy.
- Shares proxy authentication and request-reset state with the same `Curl_easy` fields used by the HTTP/1 proxy filter.
- `cf_h2_proxy_query` answers filter-chain queries like host/port and pending flush state.
- `bufq` queues provide backpressure boundaries between nghttp2 callbacks, socket I/O, and application read/write calls.

## Risks
- The implementation multiplexes session-level and stream-level flow control manually; mistakes here can stall the tunnel or over-buffer memory.
- Correct behavior depends on preserving the temporary `CF_DATA_CURRENT` association while nghttp2 callbacks run.
- Session liveness and tunnel liveness are separate; GOAWAY, closed streams, and buffered data must all be reconciled carefully.
- Proxy-auth retry through an HTTP/2 CONNECT stream is more stateful than the HTTP/1 path because it may reuse the same session while reinitializing the tunnel stream.

## Test/Build Signals
- Large explicit window sizes and manual no-auto-window-update settings show this file is tuned for throughput and backpressure behavior, not just minimal correctness.
- Extensive frame-level tracing, query hooks, and shutdown support signal that long-lived tunnel/session behavior is a first-class concern.
- The use of `bufq` for network and stream buffers indicates this code is expected to handle partial writes, partial reads, and `CURLE_AGAIN` under load.
