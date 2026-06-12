# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_submit.c

## Purpose
`nghttp2_submit.c` implements the internal submission layer that turns high-level API calls into queued outbound nghttp2 frames. It handles HEADERS, requests, responses, DATA, control frames, several HTTP/2 extension frames, and helper payload packing for SETTINGS.

## Important APIs/Data Structures
- Shared helpers:
  - `submit_headers_shared` and `submit_headers_shared_nva`: allocate an `nghttp2_outbound_item`, optionally copy data-provider state, allocate/assign stream IDs, initialize HEADERS frames, and queue them through `nghttp2_session_add_item`.
  - `submit_request_shared` and `submit_response_shared`: common request/response wrappers.
  - `set_request_flags` / `set_response_flags`: infer `END_STREAM` from presence of a data provider callback.
- Submission entry points:
  - `nghttp2_submit_headers`, `nghttp2_submit_trailer`
  - `nghttp2_submit_request`, `nghttp2_submit_request2`
  - `nghttp2_submit_response`, `nghttp2_submit_response2`
  - `nghttp2_submit_data_shared`, `nghttp2_submit_data`, `nghttp2_submit_data2`
  - `nghttp2_submit_ping`, `nghttp2_submit_rst_stream`, `nghttp2_submit_goaway`, `nghttp2_submit_shutdown_notice`, `nghttp2_submit_settings`, `nghttp2_submit_window_update`
  - extension helpers: `nghttp2_submit_push_promise`, `nghttp2_submit_altsvc`, `nghttp2_submit_origin`, `nghttp2_submit_priority_update`, `nghttp2_submit_extension`
  - flow-control helper: `nghttp2_session_set_local_window_size`
  - serializer: `nghttp2_pack_settings_payload`, `nghttp2_pack_settings_payload2`
- Key structures referenced:
  - `nghttp2_session`, `nghttp2_outbound_item`, `nghttp2_frame`
  - `nghttp2_data_provider_wrap`
  - extension payload structs stored in `item->ext_frame_payload`

## Control Flow
Most paths follow one pattern: validate session role and arguments, allocate an `nghttp2_outbound_item` from `session->mem`, initialize the appropriate `nghttp2_frame` union member, attach any copied payload state, and queue the item with `nghttp2_session_add_item`. On failure, frame-specific free helpers run before allocator cleanup.

HEADERS/request/response submission has extra branching for automatic stream ID assignment and request-vs-generic category selection. DATA submission stores the wrapped data provider in `aux_data` and creates a frame with flags deferred until transmission time. `nghttp2_submit_window_update` and `nghttp2_session_set_local_window_size` are more stateful: they mutate connection or stream window bookkeeping first and only queue a `WINDOW_UPDATE` if the resulting increment is positive. Extension helpers allocate and flatten payload buffers as needed, then mark the item as a built-in extension frame.

## Dependencies
- Internal headers: `nghttp2_submit.h`, `nghttp2_session.h`, `nghttp2_frame.h`, `nghttp2_helper.h`, `nghttp2_priority_spec.h`.
- Standard headers `string.h` and `assert.h`.
- Session services such as allocator wrappers, frame init/free helpers, NV-copy helpers, and flow-control adjust/increase helpers.

## Integration Points
- This file is the bridge between public nghttp2 submission APIs and session queueing.
- It relies heavily on `nghttp2_session_add_item` and related session helpers to make queued items visible to send-side scheduling.
- Stream and connection flow-control fields from `nghttp2_session` and `nghttp2_stream` are directly mutated here.
- Callback-based extension packing depends on `session->callbacks.pack_extension_callback` or `pack_extension_callback2`.

## Risks
- Memory ownership is delicate. Several comments note when ownership of copied NV arrays or payload buffers transfers to frame initializers or queued items.
- Some APIs intentionally no-op instead of erroring when a target stream no longer exists, especially window updates on missing streams.
- `nghttp2_submit_priority` is effectively stubbed and always returns `0`, so RFC 7540 priority submission is not implemented in this vendored snapshot.
- Role validation is strict and asymmetric: some operations are client-only, others server-only, and mistakes fail with protocol or invalid-state errors.
- Extension payload length checks are the main defense against oversized frames.

## Test/Build Signals
- Assertions guard assumptions about non-null data providers in `nghttp2_submit_data` and `nghttp2_submit_data2`.
- Return codes encode many negative-path test cases: invalid arguments, invalid state, protocol errors, stream ID exhaustion, insufficient buffer size, and allocator failure.
- The file touches both classic HTTP/2 features and newer extensions like ALTSVC, ORIGIN, and PRIORITY_UPDATE, so compatibility tests likely exercise multiple protocol eras.
