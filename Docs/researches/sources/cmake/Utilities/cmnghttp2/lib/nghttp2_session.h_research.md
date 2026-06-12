# Research: sources/cmake/Utilities/cmnghttp2/lib/nghttp2_session.h

## Purpose
`nghttp2_session.h` is the central internal contract for the vendored nghttp2 session engine. It defines the `nghttp2_session` object, inbound/outbound bookkeeping structures, option and state enums, and the internal function surface used by submission, receive, stream, flow-control, and callback code. This header is where the library's connection-level model is made explicit: stream maps, outbound queues, HPACK state, settings negotiation, GOAWAY state, flow-control windows, and extension-frame policy all live here.

## Important APIs/Data Structures
- `nghttp2_session`: owns stream storage, outbound queues (`ob_urgent`, `ob_reg`, `ob_syn`, urgency-based DATA schedulers), active outbound item state, inbound frame scratch state, HPACK deflater/inflater, callbacks, allocator, rate limiters, settings, and connection/stream accounting.
- `nghttp2_inbound_frame`: parse scratch object for one incoming frame, including decoded `nghttp2_frame`, extension payload storage, SETTINGS array storage, small/large buffers, and `nghttp2_inbound_state`.
- `nghttp2_settings_storage`: normalized storage for negotiated settings values.
- `nghttp2_active_outbound_item`: tracks the item currently being serialized plus its frame buffers and outbound state machine.
- `nghttp2_inflight_settings`: linked list of SETTINGS payloads that were sent and not yet ACKed.
- Enums:
  - `nghttp2_optmask`: internal option flags such as no auto window updates or no automatic ping ACK.
  - `nghttp2_typemask`: built-in extension frame handling for ALTSVC, ORIGIN, and PRIORITY_UPDATE.
  - `nghttp2_outbound_state`: active send pipeline states.
  - `nghttp2_inbound_state`: receive-side parser phases for headers, payload chunks, continuations, extension payloads, and ignore/error modes.
  - `nghttp2_goaway_flag`: sticky GOAWAY lifecycle flags.
- Internal entry points include:
  - queueing: `nghttp2_session_add_item`, `nghttp2_session_add_ping`, `nghttp2_session_add_goaway`, `nghttp2_session_add_window_update`, `nghttp2_session_add_settings`
  - stream lifecycle: `nghttp2_session_open_stream`, `nghttp2_session_close_stream`, `nghttp2_session_destroy_stream`, `nghttp2_session_get_stream`, `nghttp2_session_get_stream_raw`
  - receive handlers: `nghttp2_session_on_*_received` for HEADERS, PRIORITY, RST_STREAM, SETTINGS, PUSH_PROMISE, PING, GOAWAY, WINDOW_UPDATE, ALTSVC, ORIGIN, PRIORITY_UPDATE, DATA
  - send/flow control: `nghttp2_session_pack_data`, `nghttp2_session_pop_next_ob_item`, `nghttp2_session_get_next_ob_item`, `nghttp2_session_update_local_settings`, `nghttp2_session_update_recv_connection_window_size`, `nghttp2_session_update_recv_stream_window_size`

## Control Flow
This header describes a session split between inbound parsing and outbound scheduling. Incoming bytes advance `nghttp2_inbound_state` through header parsing, payload accumulation, continuation handling, and extension dispatch; completed frames are routed to a type-specific `nghttp2_session_on_*_received` hook. Outbound work is assembled as `nghttp2_outbound_item` objects and placed into queue classes based on urgency and stream-creation constraints. DATA traffic is additionally scheduled through urgency buckets when RFC 9218 priorities are in play. Flow-control mutations, settings changes, and GOAWAY handling feed back into stream/accounting fields on `nghttp2_session`, so most major code paths converge through this structure.

## Dependencies
- Public API types from `<nghttp2/nghttp2.h>`.
- Internal support headers:
  - `nghttp2_map.h` for stream lookup storage.
  - `nghttp2_frame.h` for frame representations.
  - `nghttp2_hd.h` for HPACK state.
  - `nghttp2_stream.h` for per-stream state.
  - `nghttp2_outbound_item.h`, `nghttp2_buf.h`, `nghttp2_callbacks.h`, `nghttp2_mem.h`, `nghttp2_ratelim.h`, `nghttp2_int.h`.

## Integration Points
- `nghttp2_submit.c` calls the queueing APIs and relies on `session->next_stream_id`, server/client flags, settings, callbacks, and flow-control fields.
- `nghttp2_stream.c` imports this header for the root stream symbol and for stream/session coordination.
- Any receive-side implementation file must obey the state, queue, and callback contracts declared here.
- Tests can manipulate `nghttp2_enable_strict_preface` to relax preface behavior.

## Risks
- This header exposes a large mutable object with many coupled counters and flags; any implementation drift can cause subtle state-machine bugs.
- Several limits are security relevant: outbound ACK flood limit, reserved stream cap, continuation count, stream reset/glitch rate limiting.
- The stream and connection window fields allow negative intermediate states due to reduction logic; callers must use the helper APIs consistently.
- Built-in extension handling and user extension handling are separate mechanisms, so mismatched bitmasks could silently drop or unexpectedly consume frames.

## Test/Build Signals
- It is a pure header, so build signals are compile-time: any change here fans out across most nghttp2 internal compilation units.
- Comments explicitly mention test-specific behavior via `nghttp2_enable_strict_preface`.
- The dense set of documented return codes and state descriptions suggests implementations are expected to be validated with protocol-state and error-path tests rather than simple unit tests alone.
