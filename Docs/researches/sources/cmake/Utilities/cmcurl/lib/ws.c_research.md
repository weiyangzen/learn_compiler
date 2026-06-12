# Research: sources/cmake/Utilities/cmcurl/lib/ws.c

## Purpose
This file implements curl's WebSocket protocol support on top of the HTTP upgrade path. It builds client handshake headers, accepts the `101 Switching Protocols` transition, decodes inbound frames, encodes outbound frames, supports callback mode and `CONNECT_ONLY` mode, and exposes the public `curl_ws_*` send/receive APIs.

## Important APIs/data structures
The central runtime object is `struct websocket`, which bundles:

- `struct ws_decoder dec`
- `struct ws_encoder enc`
- receive/send `bufq` instances
- current receive metadata `struct curl_ws_frame recvframe`
- one pending control frame

Important exported functions in this file are:

- `Curl_ws_request`
- `Curl_ws_accept`
- `curl_ws_recv`
- `curl_ws_send`
- `curl_ws_meta`
- `curl_ws_start_frame`
- `Curl_protocol_ws`

Key internal helpers include:

- frame opcode/flag conversion: `ws_frame_firstbyte2flags`, `ws_frame_flags2firstbyte`
- decode state machine: `ws_dec_read_head`, `ws_dec_pass_payload`, `ws_dec_pass`
- encode state machine: `ws_enc_add_frame`, `ws_enc_write_head`, `ws_enc_write_payload`, `ws_enc_send`
- transport flushing: `ws_flush`, `ws_send_raw`, `ws_send_raw_blocking`
- callback integration adapters: `ws_cw_write` and `cr_ws_read`

## Control flow
Handshake setup begins with `Curl_ws_request`, which appends `Upgrade: websocket`, `Sec-WebSocket-Version: 13`, and a fresh base64 nonce for `Sec-WebSocket-Key`, then marks the HTTP request as an upgrade attempt.

After a successful HTTP 101 response, `Curl_ws_accept` creates or resets `struct websocket`, stores it in connection metadata under `CURL_META_PROTO_WS_CONN`, installs a content-decoding writer for incoming frames, optionally installs an encoding reader for uploads, and either buffers leftover payload bytes for `CONNECT_ONLY` mode or forwards them into the writer chain.

Inbound data path:

1. Raw bytes accumulate in a `bufq`.
2. `ws_dec_pass` advances a decoder state machine through header parsing and payload forwarding.
3. `ws_cw_dec_next` or `ws_client_collect` handles frame payload delivery, metadata updates, and automatic PONG replies.
4. `curl_ws_recv` loops until it has a deliverable frame fragment or needs more network input.

Outbound data path:

1. `curl_ws_send` chooses raw mode or framed mode.
2. Framed mode uses `ws_enc_send` to open a frame, mask payload bytes, buffer them, and flush to the network.
3. `ws_flush` writes buffered bytes, handling blocking vs nonblocking behavior and retry conditions.
4. `curl_ws_start_frame` lets callers begin a frame explicitly before sending payload chunks.

The file also provides upload-side transparent framing by inserting a client reader that converts outgoing body data into WebSocket binary frames.

## Dependencies
The implementation is built unless `CURL_DISABLE_WEBSOCKETS` is defined; the header also requires HTTP support.

It depends on curl internals across HTTP, transfer, and buffer layers:

- `url.h`, `connect.h`, `sendf.h`, `transfer.h`, `select.h`
- `bufq.h`
- `curlx/dynbuf.h`, `curlx/base64.h`, `curlx/strparse.h`, `curlx/strcopy.h`
- `multiif.h`, `easyif.h`, `curl_trc.h`
- `rand.h`

## Integration points
This file integrates WebSocket behavior into curl's HTTP protocol stack through `Curl_protocol_ws`, which reuses HTTP connection setup and response writers.

It stores per-connection WebSocket state in connection metadata, allowing both callback-driven transfers and later `CONNECT_ONLY` API calls to access the same decoder/encoder state.

The writer and reader adapters connect WebSocket framing to curl's generic content decode/encode chains rather than creating a separate transport stack.

## Risks
Frame correctness is stateful and subtle. Fragment continuation, payload-length accounting, masking, and `CURLE_AGAIN` handling all interact; mistakes would corrupt framing or duplicate payload.

Automatic PONG support currently only works for single-frame payload completion points, as the code notes explicitly.

Control frames are limited to one pending frame. New pending control frames overwrite old ones, which is simple but can lose intermediate control intents under high activity.

Raw mode bypasses framing invariants entirely and requires stricter caller discipline. The API enforces some guardrails, but once in raw mode curl no longer validates WebSocket semantics.

The RFC 6455 response validation comments in `Curl_ws_accept` are not matched by visible implementation of `Sec-WebSocket-Accept`, extensions, or subprotocol verification in this file slice, so either that validation happens elsewhere in the HTTP upgrade path or it is incomplete here.

## Test/build signals
The file contains several debug hooks and observability aids:

- verbose opcode/name tracing under `CURLVERBOSE`
- `DEBUGBUILD` environment overrides such as `CURL_WS_CHUNK_SIZE`, `CURL_WS_CHUNK_EAGAIN`, and `CURL_WS_FORCE_ZERO_MASK`

Non-WebSocket builds compile fallback `CURLE_NOT_BUILT_IN` stubs for the public API, which is a clear build-time signal.

There are no embedded unit tests in this file, so validation relies on integration tests that exercise upgrade, callback decoding, `CONNECT_ONLY` send/recv, fragmentation, and retry behavior.
