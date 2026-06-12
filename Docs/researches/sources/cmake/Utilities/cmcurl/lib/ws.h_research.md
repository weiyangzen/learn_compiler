# Research: sources/cmake/Utilities/cmcurl/lib/ws.h

## Purpose
This header exposes curl's internal WebSocket protocol entry points and protocol registration symbol. It is the boundary between generic HTTP/transfer code and the dedicated WebSocket implementation in `ws.c`.

## Important APIs/data structures
The main declarations are:

- `extern const struct Curl_protocol Curl_protocol_ws`
- `Curl_ws_request`
- `Curl_ws_accept`

It also defines the connection-metadata key `CURL_META_PROTO_WS_CONN`, which is how `ws.c` stores per-connection `struct websocket` state.

## Control flow
The interface suggests a simple upgrade lifecycle:

1. `Curl_ws_request` appends the required upgrade headers to an HTTP request.
2. After a `101` response, `Curl_ws_accept` finalizes the switch from HTTP to WebSocket handling and installs runtime framing state on the connection.
3. `Curl_protocol_ws` plugs those behaviors into curl's protocol dispatch table.

In disabled builds, the header collapses `Curl_ws_request` to `CURLE_OK` and `Curl_ws_free` to a no-op style macro, avoiding call-site churn.

## Dependencies
It includes `curl_setup.h` and is only active when both WebSockets and HTTP are enabled, specifically when neither `CURL_DISABLE_WEBSOCKETS` nor `CURL_DISABLE_HTTP` is defined.

The declarations reference `Curl_easy`, `dynbuf`, and `Curl_protocol`, so consumers must already be inside curl's internal protocol layer.

## Integration points
This header is consumed by HTTP upgrade logic and by the `ws.c` implementation itself. The metadata key is especially important because both callback mode and `CONNECT_ONLY` mode later recover the same connection-level websocket state through it.

`Curl_protocol_ws` integrates WebSocket support as an HTTP-based protocol rather than as a standalone transport.

## Risks
The compile-time fallback macros hide the feature cleanly, but they also mean callers can accidentally assume a real WebSocket path exists when the build has it disabled.

The header exposes only setup/accept declarations, not the full public `curl_ws_*` API; that split is correct for internal layering but can make code navigation harder because part of the WebSocket surface is declared elsewhere.

## Test/build signals
The primary build signal is macro gating on both WebSocket and HTTP support.

There is no runtime logic or tests here. Correctness is validated by `ws.c` and by higher-level upgrade/integration tests.
