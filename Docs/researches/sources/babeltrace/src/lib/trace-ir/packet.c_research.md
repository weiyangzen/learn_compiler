# Research: sources/babeltrace/src/lib/trace-ir/packet.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/packet.c`
- Implements packet runtime objects: creation from a stream, pooled creation, freezing/reset/recycle, destruction, and borrowing of stream/context field.
- `bt_packet_new()` creates a shared object whose release function is `bt_packet_recycle`, retains the owning stream, and materializes a packet-context structure field if the stream class has one.
- Dependencies are stream/stream-class internals, field creation/reset, and object-pool behavior. Integration role is parallel to events: packets are stream-owned pooled runtime containers.
- Risk/study note: recycle ordering mirrors event/snapshot patterns and is critical because the pool is owned by the stream; any added packet-owned refs would need corresponding reset logic.
