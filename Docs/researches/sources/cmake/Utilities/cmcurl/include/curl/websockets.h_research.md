# Research: sources/cmake/Utilities/cmcurl/include/curl/websockets.h

## Purpose
`websockets.h` exposes libcurl’s public WebSocket frame send/receive API on top of an easy handle that has already established a connection.

## Important APIs/data structures
- Frame metadata carrier: `struct curl_ws_frame` with `age`, `flags`, `offset`, `bytesleft`, and `len`.
- Frame kind/behavior bits: `CURLWS_TEXT`, `CURLWS_BINARY`, `CURLWS_CONT`, `CURLWS_CLOSE`, `CURLWS_PING`, `CURLWS_OFFSET`, `CURLWS_PONG`.
- Data-path functions: `curl_ws_recv`, `curl_ws_send`, `curl_ws_start_frame`, `curl_ws_meta`.
- Easy option bitmask values referenced from `curl.h`: `CURLWS_RAW_MODE`, `CURLWS_NOAUTOPONG`.

## Control flow
The comments define a connected-socket workflow similar to `curl_easy_recv`/`curl_easy_send`: first obtain a successful easy-handle connection in connect-only mode, then receive websocket payload chunks with `curl_ws_recv` or send them with `curl_ws_send`. For fragmented or predeclared framing, callers can use `curl_ws_start_frame` to stage a frame header before all payload bytes are supplied. `curl_ws_meta` exposes the latest frame metadata associated with the handle.

## Dependencies
- Depends on `CURL`, `CURLcode`, `curl_off_t`, `size_t`, and `CURL_EXTERN` from the core curl headers.
- Does not include headers itself.

## Integration points
- `curl.h` includes this file and also defines `CURLOPT_WS_OPTIONS`, which uses the `CURLWS_RAW_MODE` and `CURLWS_NOAUTOPONG` bits documented here.
- The API complements `curl_easy_recv`/`curl_easy_send` for websocket-aware framing instead of raw socket byte streams.
- Frame metadata can be paired with application protocol logic that needs opcode, fragmentation, or close/ping state.

## Risks
- The comments explicitly require prior successful `curl_easy_perform` with `CURLOPT_CONNECT_ONLY`; misuse outside that state is a lifecycle risk.
- `curl_ws_start_frame` can fail if a previous frame is incomplete, so callers need their own framing state discipline.
- `struct curl_ws_frame.age` is documented as zero, implying future extensibility; callers should not infer more meaning from it.
- Raw mode and autopong suppression options move more protocol responsibility to the application.

## Test/build signals
- The presence of this header and `CURLOPT_WS_OPTIONS` in `curl.h` shows the vendored libcurl snapshot includes first-class WebSocket support.
- The frame flags and metadata fields provide direct conformance targets for fragmentation, continuation, ping/pong, and close-frame tests.
- `curl_ws_meta` gives a narrow inspection point for validating receive sequencing without parsing raw buffers alone.
