# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_session.c

## Purpose
This file implements the core HTTP/2 session engine for the vendored `nghttp2` library. It owns connection-level state, stream lifecycle, outbound frame scheduling/serialization, inbound frame parsing/validation, flow control bookkeeping, SETTINGS negotiation, GOAWAY shutdown handling, and the callback bridge to the embedding application. In practice, this is the central state machine that turns application submissions into wire frames and incoming bytes into stream/session events.

## Important APIs / Data Structures
- `nghttp2_session_client_new*`, `nghttp2_session_server_new*`, `nghttp2_session_del`: allocate, initialize, and destroy `nghttp2_session`, including HPACK inflater/deflater state, frame buffers, stream map, inbound parser state, and priority queues.
- `nghttp2_session_mem_send2`, `nghttp2_session_send`: drive the outbound state machine. They pull queued items, serialize frames via `session_prep_frame`, invoke send callbacks, and run post-send bookkeeping in `session_after_frame_sent1/2`.
- `nghttp2_session_mem_recv2`, `nghttp2_session_recv`: drive the inbound parser. `nghttp2_session_mem_recv2` is a large state machine over `session->iframe.state` that validates the preface, frame headers, padding, CONTINUATION chains, payload parsing, and callback dispatch.
- `nghttp2_session_open_stream`, `nghttp2_session_close_stream`, `nghttp2_session_destroy_stream`, `nghttp2_session_close_stream_if_shut_rdwr`: manage `nghttp2_stream` objects in `session->streams`, update incoming/outgoing stream counters, and clean up attached outbound items.
- `nghttp2_session_on_*_received` and `session_process_*_frame` functions: per-frame handlers for HEADERS, DATA, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE, ALTSVC, ORIGIN, PRIORITY_UPDATE, and extensions.
- `nghttp2_session_update_local_settings`, `nghttp2_session_on_settings_received`: apply acknowledged local SETTINGS and process peer SETTINGS, including HPACK table changes and initial window propagation.
- Key structures visible in this file are `nghttp2_session`, `nghttp2_stream`, `nghttp2_inbound_frame`, `nghttp2_outbound_item`, `nghttp2_active_outbound_item`, `nghttp2_settings_storage`, `nghttp2_inflight_settings`, and the per-urgency scheduler queues under `session->sched[]`.

## Control Flow
- Session creation flows through `session_new`. It sets default connection windows, initializes local/remote SETTINGS snapshots, enables optional behavior from `nghttp2_option`, sets up rate limiters, HPACK contexts, outbound buffers, stream map, parser state, and client/server preface behavior.
- Outbound work is selected by priority in `nghttp2_session_get_next_ob_item` / `nghttp2_session_pop_next_ob_item`: urgent queue first, then regular queue, then SYN queue if concurrent stream limits allow, then scheduled DATA if the remote connection window is positive.
- `session_prep_frame` is the main serializer/predicate layer. It validates whether a frame is currently legal, may create/open streams for request HEADERS, packs frame payloads, applies padding, updates `last_sent_stream_id`, and converts callback failures or deferred DATA production into stream deferral or `RST_STREAM`.
- After bytes are handed off, `session_after_frame_sent1` applies semantic effects: decrementing remote flow-control windows for DATA, transitioning stream state after HEADERS, closing streams after END_STREAM/RST_STREAM, handling GOAWAY side effects, and triggering follow-on DATA submission from headers auxiliary data. `session_after_frame_sent2` then resets or advances the active outbound buffer state, including CONTINUATION progression.
- Inbound processing is a byte-driven loop in `nghttp2_session_mem_recv2`. It begins with client magic / first SETTINGS handling, then repeatedly parses frame headers, validates size and flags, dispatches to frame-specific sub-states, inflates header blocks across CONTINUATION frames, updates flow-control windows for DATA and padding, and finally calls `session_process_*_frame` helpers once the full payload is assembled.
- HEADERS handling routes through `session_process_headers_frame`, which classifies the header block as request, response, push response, or general headers based on stream existence and state. The `nghttp2_session_on_*_headers_received` helpers enforce stream-ID rules, stream state rules, concurrent stream limits, GOAWAY rules, and begin-header callbacks.
- SETTINGS reception has two phases: parse/collect entries in `session_process_settings_frame`, then semantic application in `nghttp2_session_on_settings_received`. ACKs consume entries from the `inflight_settings_head` queue and update local settings; non-ACK frames mutate remote settings and usually enqueue an ACK unless the session is closing.
- Shutdown is coordinated through GOAWAY flags and `session_terminate_session`. Termination sets inbound parsing to ignore all further frames, submits a GOAWAY with optional reason text, and later `session_close_stream_on_goaway` closes streams above the accepted last-stream-id.

## Dependencies
- Public/private nghttp2 headers included at the top drive most of the functionality: `nghttp2_session.h`, `nghttp2_helper.h`, `nghttp2_priority_spec.h`, `nghttp2_option.h`, `nghttp2_http.h`, `nghttp2_pq.h`, `nghttp2_extpri.h`, `nghttp2_time.h`, `nghttp2_debug.h`, and `nghttp2_submit.h`.
- HPACK compression and decompression are delegated to `nghttp2_hd_deflate_*` and `nghttp2_hd_inflate_*`.
- Stream storage depends on `nghttp2_map_*`; scheduling depends on `nghttp2_pq_*` and outbound queues.
- Frame parsing/packing depends on helpers such as `nghttp2_frame_pack_*`, `nghttp2_frame_unpack_*`, `nghttp2_frame_iv_copy`, and padding/header-block helper routines.
- HTTP-message semantic checks are delegated to helpers like `nghttp2_http_record_request_method` and `nghttp2_http_on_data_chunk` when HTTP messaging enforcement is enabled.
- The file relies heavily on application callbacks stored in `session->callbacks` for I/O, header/data events, extension parsing, stream closure, and error reporting.

## Integration Points
- The embedding application interacts primarily through the session API and callback table. This file expects caller-supplied `send_callback`/`send_callback2`, `recv_callback`/`recv_callback2`, frame lifecycle callbacks, header/data callbacks, stream close callbacks, error callbacks, and optional extension callbacks.
- Higher-level submission code integrates through queued `nghttp2_outbound_item` structures and helper APIs such as `nghttp2_submit_data_shared`, `nghttp2_session_add_settings`, `nghttp2_session_add_goaway`, `nghttp2_session_add_rst_stream`, `nghttp2_session_add_ping`, and other add/submit helpers implemented here or in related files.
- The session’s behavior is parameterized by `nghttp2_option`, including auto window update, extension receive masks, header block limits, rate limiting, maximum SETTINGS count, and whether to skip HTTP messaging enforcement or specific RFC 9113 whitespace validation.
- This file also serves as the integration boundary between connection-level parsing and per-stream state in `nghttp2_stream`; stream objects are opened, updated, scheduled, deferred, resumed, and destroyed here.

## Risks
- The file is a very large monolithic state machine, over 8k lines, with many interdependent flags and counters. Regressions are likely if changes touch stream states, GOAWAY flags, or inbound parser states without full protocol-path coverage.
- Error handling mixes fatal errors, non-fatal library errors, ignored payload/header-block paths, callback-generated pauses, and automatic RST/GOAWAY generation. A small change can alter whether the library tears down the connection, resets a stream, or silently ignores input.
- Flow-control accounting is spread across send and receive paths and includes special handling for padding, ignored DATA, deferred sending, and auto-vs-manual window updates. Off-by-one or ordering mistakes here can deadlock streams or violate peer windows.
- Stream concurrency and lifecycle counters are manually maintained (`num_outgoing_streams`, `num_incoming_streams`, `num_incoming_reserved_streams`, `num_idle_streams`, `num_closed_streams`). Incorrect counter updates would affect `want_read`, `want_write`, stream admission, and GOAWAY completion.
- Header block processing crosses HEADERS/PUSH_PROMISE/CONTINUATION states and can switch into ignore modes while still consuming compressed data. Changes here risk desynchronizing HPACK state or incorrectly escalating stream errors into connection errors.
- Extension handling is split between built-in and user-defined frame types, with rate-limited ignore behavior when callbacks are absent. Incorrect masks or callback assumptions could silently drop frames or over-accept invalid ones.

## Test / Build Signals
- There are no tests in this file, but it exposes internal quality signals through `assert(...)` usage, `DEBUGF(...)` traces, and `#ifdef DEBUGBUILD` logging branches. Those indicate the file is expected to be exercised under debug builds for protocol-path diagnosis.
- Several paths explicitly guard protocol invariants and return library error codes such as `NGHTTP2_ERR_PROTO`, `NGHTTP2_ERR_FRAME_SIZE_ERROR`, `NGHTTP2_ERR_FLOW_CONTROL`, `NGHTTP2_ERR_TOO_MANY_CONTINUATIONS`, and `NGHTTP2_ERR_FLOODED`; these are strong candidates for existing external conformance tests even though they are not defined here.
- Constructor and teardown code show this unit must build cleanly with HPACK, stream-map, priority-queue, frame-packing, and callback infrastructure linked in; it is not a standalone translation unit.
- The presence of strict preface handling (`nghttp2_enable_strict_preface`), SETTINGS flood protection, glitch/reset rate limiting, and RFC-specific validation flags suggests build/test configurations likely exercise both strict default protocol behavior and option-controlled compatibility modes.
