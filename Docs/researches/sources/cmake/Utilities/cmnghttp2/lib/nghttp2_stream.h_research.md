# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_stream.h

## Purpose
`nghttp2_stream.h` defines the internal stream object and the enums and helper declarations that model HTTP/2 stream lifecycle, shutdown state, deferred send reasons, and HTTP semantic validation flags. It is the per-stream companion to `nghttp2_session.h`.

## Important APIs/Data Structures
- `nghttp2_stream_state`: internal lifecycle states such as `INITIAL`, `OPENING`, `OPENED`, `CLOSING`, `RESERVED`, and `IDLE`.
- `nghttp2_shut_flag`: read/write shutdown bits.
- `nghttp2_stream_flag`: push/closed/deferred flags plus policy flags for client priorities and RFC 9113 whitespace validation.
- `nghttp2_http_flag`: per-stream HTTP semantic tracking, including pseudo-header presence, method/path/scheme categories, expected final response, and parsed priority header status.
- `struct nghttp2_stream`: stores:
  - protocol state and shutdown flags
  - scheduling fields (`pq_entry`, `cycle`, `seq`, `pending_penalty`, `queued`)
  - flow-control fields (`remote_window_size`, `recv_window_size`, `consumed_size`, `recv_reduction`, `local_window_size`)
  - HTTP/body tracking (`content_length`, `recv_content_length`, `status_code`, `http_flags`)
  - active outbound item pointer and `last_writelen`
  - user data and extension priorities (`extpri`, `http_extpri`)
- Function declarations cover initialization, shutdown, defer/resume, window updates, promise fulfillment, item attach/detach, and accessors for state/tree metadata.

## Control Flow
The header itself is declarative, but its comments define the expected stream-state transitions for both local and remote initiators. The documented flow is: streams begin in `INITIAL`, move to `OPENING` when the initiating HEADERS is sent or received, then to `OPENED` when the opposite side's response/headers phase occurs; reserved pushed streams use `RESERVED`, and `CLOSING` captures post-RST retention. The helper prototypes indicate that flow-control window rebasing and deferred item transitions are expected to be common mutations on active streams.

## Dependencies
- Public nghttp2 API header.
- Internal headers for outbound items, stream map/pq entries, and integer helpers: `nghttp2_outbound_item.h`, `nghttp2_map.h`, `nghttp2_pq.h`, `nghttp2_int.h`.

## Integration Points
- `nghttp2_session.h` embeds `nghttp2_stream` objects, exposes a global root stream, and calls these helpers across session operations.
- `nghttp2_submit.c` indirectly depends on `item`, window fields, and defer flags when enqueuing DATA/HEADERS traffic.
- Header validation and HTTP semantics logic elsewhere in nghttp2 uses the `http_flags` bitfield defined here.

## Risks
- The struct packs a wide range of concerns into one object, so partial initialization or inconsistent flag management would break both protocol and scheduling behavior.
- The `NGHTTP2_STREAM_FLAG_*` semantics are overloaded: some bits mean transport state, others express policy toggles.
- Window size update helpers return only success/failure, so callers need external context to recover from overflow paths.

## Test/Build Signals
- The detailed state-transition comments are effectively a behavioral spec for tests.
- Compile-time dependencies are broad enough that incompatible struct changes would surface immediately across nghttp2 internals.
- Exposed flags for RFC 9218 and RFC 9113 handling indicate protocol-conformance tests are important consumers of this contract.
