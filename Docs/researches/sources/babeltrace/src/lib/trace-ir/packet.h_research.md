# Research: sources/babeltrace/src/lib/trace-ir/packet.h

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/packet.h`
- Declares `struct bt_packet`: object header, optional packet-context structure field, owning stream, and `frozen`.
- Provides dev-mode freeze macro and declares `bt_packet_new`, `bt_packet_recycle`, and `bt_packet_destroy`.
- Integration role is straightforward: packet context is represented as a structure field rooted at `BT_FIELD_LOCATION_SCOPE_PACKET_CONTEXT`.
- Study note: there is no explicit packet-class type; packets are shaped entirely by the owning stream class.
