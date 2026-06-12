# Research: sources/cmake/Utilities/cmcurl/lib/cf-h1-proxy.c

## Purpose
This file implements the HTTP/1.x CONNECT proxy tunnel as a connection filter. It drives CONNECT request creation, incremental send/receive, proxy-auth retry handling, and transition from proxy bootstrap to a transparent tunneled transport.

## Important APIs/Data Structures
- `struct h1_tunnel_state` stores request/response buffers, bytes sent, header parsing state, content/chunk ignore state, and tunnel state.
- `Curl_cft_h1_proxy` is the registered filter type.
- Exported insertion API: `Curl_cf_h1_proxy_insert_after`.
- Core helpers include `start_CONNECT`, `send_CONNECT`, `recv_CONNECT_resp`, `single_header`, `on_resp_header`, `H1_CONNECT`, and state-transition helper `h1_tunnel_go_state`.

## Control Flow
`cf_h1_proxy_connect` first connects the lower filter chain, lazily allocates tunnel state, and then runs `H1_CONNECT`. The tunnel state machine moves through `INIT -> CONNECT -> RECEIVE -> RESPONSE -> ESTABLISHED` or `FAILED`. Request generation uses `Curl_http_proxy_create_CONNECT` and serializes an HTTP/1.0 or HTTP/1.1 head into `request_data`. Sending is incremental and nonblocking. Response handling reads one byte at a time to avoid race conditions, reconstructs header lines including folded-line handling, forwards authentication headers into `Curl_http_input_auth`, and ignores response bodies for proxy-auth failures when required. If auth handling produces `data->req.newurl`, the tunnel either resets in-place or forces lower-layer reconnect on connection-close semantics before retrying. A final non-2xx response without a retry path becomes `CURLE_COULDNT_CONNECT`; a 2xx response resets proxy-auth request state and frees tunnel buffers.

## Dependencies
- Uses HTTP request generation/parsing helpers from `http.h`, `http1.h`, `http_proxy.h`, and chunked-decoding support.
- Depends on connection filters, progress timing, and transfer reset helpers from curl core.
- Uses `dynbuf` for request and header accumulation.

## Integration Points
- Sits above an established TCP/TLS-to-proxy connection and below the real application protocol.
- Interacts with proxy authentication state in `Curl_easy`, including `data->state.authproxy`, `data->req.proxyuserpwd`, and `Curl_http_auth_act`.
- Advertises socket poll interest based on whether it still needs to send the CONNECT or receive its response.

## Risks
- The byte-at-a-time receive loop is safe for parsing but can be performance-sensitive under very large proxy response headers.
- Folded-header support preserves compatibility but also inherits complexity from obsolete HTTP/1.x header syntax.
- The tunnel must partially reset request/progress state after success; missing one of those resets would contaminate the real request with CONNECT bookkeeping.

## Test/Build Signals
- Detailed state names and abundant trace points indicate this code is intended to be debugged as a state machine.
- Explicit handling of `407`, chunked bodies, content lengths, connection-close retries, and timeouts shows proxy interoperability paths are a major correctness surface.
