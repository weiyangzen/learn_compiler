# Research: sources/babeltrace/include/babeltrace2/trace-ir/packet.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/packet.h`
- Purpose: Public API for trace packets, a conceptual grouping of events within a stream.
- Important symbols/configuration: Opaque `bt_packet`; creation via `bt_packet_create()` only when the parent stream class supports packets; accessors `bt_packet_borrow_stream*()` and `bt_packet_borrow_context_field*()`; refcount API plus convenience macros `BT_PACKET_PUT_REF_AND_RESET` and `BT_PACKET_MOVE_REF`.
- Dependencies: Includes `babeltrace2/types.h`; packet creation/access is coupled to stream and field abstractions.
- Integration role: Packets sit between streams and events in trace formats that support them. Their context field provides per-packet shared data, and packet existence affects which message constructors callers must use.
- Risks: `bt_packet_create()` has a strict precondition on stream-class packet support. Context field may be `NULL`. Borrowed references follow lifetime of the owning packet only.
- Study notes: This header is thin by design; most packet shape is configured upstream in `stream-class.h` through packet support and packet context field class.
