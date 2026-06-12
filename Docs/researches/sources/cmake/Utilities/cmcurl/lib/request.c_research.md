# Research: sources/cmake/Utilities/cmcurl/lib/request.c

## Purpose
`request.c` manages libcurl's per-request send/receive state for a `Curl_easy`. It owns request lifetime resets, buffered request sending, upload completion signaling, request I/O interest flags, and coordination with client reader/writer stacks.

## Important APIs/Data Structures
- `struct SingleRequest` is declared in `request.h`; this file initializes, resets, advances, and frees it.
- `Curl_req_init`, `Curl_req_start`, `Curl_req_soft_reset`, `Curl_req_hard_reset`, `Curl_req_done`, and `Curl_req_free` define the request lifecycle.
- `Curl_req_send` and `Curl_req_send_more` are the main buffered-send entry points.
- `Curl_req_want_send`, `Curl_req_want_recv`, `Curl_req_done_sending`, `Curl_req_sendbuf_empty`, `Curl_req_abort_sending`, and `Curl_req_stop_send_recv` expose low-level transport readiness semantics.
- Internal helpers `xfer_send`, `req_send_buffer_flush`, `req_flush`, `add_from_client`, and `req_set_upload_done` do the actual buffered upload work.

## Control Flow
- `Curl_req_init` zeroes the structure for first use. `Curl_req_start` records request start time and delegates to `Curl_req_soft_reset`.
- `Curl_req_soft_reset` clears per-request flags and counters, starts the client reader/writer stack, and initializes or resizes the send buffer according to `upload_buffer_size`.
- `Curl_req_send` either attempts a direct one-shot send for header-only requests that fit a single chunk or enqueues the request bytes into `sendbuf` and delegates to `Curl_req_send_more`.
- `Curl_req_send_more` opportunistically reads more request body bytes from the client reader stack into the send buffer and then calls `req_flush`.
- `req_flush` drains buffered bytes through `xfer_send`, flushes lower-level pending transport data, emits a zero-byte EOS send when needed, optionally performs half-close shutdown, and finally marks upload complete via `req_set_upload_done`.
- `req_set_upload_done` clears send interest, timestamps post-transfer, informs the reader stack, logs completion, and closes the sending side in the transfer layer.
- Hard reset and free paths release auth strings, cookie host state, resolver data, client stacks, and send buffers while preserving the right baseline fields for the next request.

## Dependencies
- Depends heavily on libcurl's transfer stack: client readers/writers, `Curl_xfer_send`, `Curl_xfer_flush`, send shutdown, progress tracking, DoH resolve cleanup, and buffered queue helpers.
- Uses `cfilters.h`, `sendf.h`, `transfer.h`, `url.h`, `progress.h`, `doh.h`, and `curlx/dynbuf.h`.

## Integration Points
- HTTP, RTSP, and any protocol using the generic request machinery rely on this file for upload buffering and request completion semantics.
- Progress accounting is updated here for bytes actually written, not just bytes staged.
- Rate-limit blocking feeds directly into `Curl_req_want_send` and `Curl_req_want_recv`.

## Risks
- This code sits at the boundary between protocol framing and transport flushing; subtle bugs can cause duplicate sends, premature EOS, or request bodies stuck in buffers.
- Direct-send optimization only applies when the request fits in one sendbuf chunk and has no body. Changing those conditions without understanding retry semantics can break partial-write recovery.
- Shutdown-on-request-complete behavior is optional and error-tolerant in some modes; misuse of `shutdown_err_ignore` could hide real server-side issues.

## Test/Build Signals
- No file-level compile guards: this is core request machinery.
- There are no `UNITTEST` entry points, but the logic is observable through protocol uploads, `Expect: 100-continue` style flows, pausing, and send-buffer behavior.
- Debug-only `CURL_SMALLREQSEND` can force short initial sends and is a useful runtime signal for exercising retry paths.
