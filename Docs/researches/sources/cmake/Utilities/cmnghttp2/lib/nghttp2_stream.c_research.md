# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_stream.c

## Purpose
`nghttp2_stream.c` implements the minimal per-stream state transitions and bookkeeping helpers used by the vendored nghttp2 session layer. It initializes stream objects, tracks deferred outbound items, updates flow-control windows when peer settings change, and exposes helpers that translate internal stream flags into protocol-visible stream states.

## Important APIs/Data Structures
- `nghttp2_stream_init`: populates all key `nghttp2_stream` fields, including IDs, windows, HTTP bookkeeping, scheduling fields, and extension priority defaults.
- `nghttp2_stream_shutdown`: ORs read/write shutdown bits into `shut_flags`.
- `nghttp2_stream_attach_item` / `nghttp2_stream_detach_item`: bind or clear the stream's active outbound item pointer.
- `nghttp2_stream_defer_item` / `nghttp2_stream_resume_deferred_item`: manage deferred reasons in `flags`.
- `nghttp2_stream_check_deferred_item` and `_by_flow_control`: test the deferred state.
- `nghttp2_stream_update_remote_initial_window_size` and `_local_initial_window_size`: adjust stream window fields with overflow checking.
- `nghttp2_stream_promise_fulfilled`: converts a reserved pushed stream into an opened stream.
- `nghttp2_stream_get_state`: maps internal flags and shutdown state to `nghttp2_stream_proto_state`.
- Stubbed tree navigation helpers return `NULL` or defaults: `nghttp2_stream_get_parent`, sibling/child getters, weight getters.

## Control Flow
Initialization is straight-line field setup. Attachment/defer/resume helpers enforce invariants with `assert`, then mutate `item` and flag bits. Window update helpers funnel through `update_initial_window_size`, which computes a 64-bit adjusted value and rejects underflow/overflow outside `INT32_MIN..NGHTTP2_MAX_WINDOW_SIZE`. `nghttp2_stream_get_state` is the main branching function: it first special-cases the global root stream, then closed streams, then reserved push states, then half-closed read/write states, and finally returns idle or open.

## Dependencies
- `nghttp2_stream.h` for the type definitions.
- `nghttp2_session.h` for access to `nghttp2_stream_root`.
- `nghttp2_helper.h`, `nghttp2_debug.h`, `nghttp2_frame.h`.
- Standard `assert.h`.

## Integration Points
- Session code creates streams through `nghttp2_session_open_stream` and then relies on these helpers for state mutation and window maintenance.
- Submit/send paths attach outbound items to streams and mark them deferred when flow control or user callbacks block progress.
- Public protocol-state getters ultimately depend on the translation logic in `nghttp2_stream_get_state`.

## Risks
- Several dependency-tree accessors are stubbed out and always return `NULL` or constants, which means any upstream caller expecting a full priority tree in this vendored copy would get degraded behavior.
- `nghttp2_stream_free` is intentionally empty, so ownership for any associated resources must remain elsewhere.
- The deferred-item helpers assume `stream->item` is non-null; misuse becomes an assertion failure in debug builds and undefined behavior in release builds.

## Test/Build Signals
- Debug logging is compiled through `DEBUGF`, so instrumentation exists for attach/detach/defer/resume paths.
- Assertions encode key invariants around deferred flags and attached items.
- The file is small and behaviorally focused, so targeted unit tests around state translation and window overflow boundaries are the likely validation surface.
