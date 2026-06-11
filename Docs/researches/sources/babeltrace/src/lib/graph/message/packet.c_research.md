# Research: sources/babeltrace/src/lib/graph/message/packet.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/message/packet.c`
Purpose: implements pooled packet-beginning and packet-end message creation, destruction, recycling, and clock-snapshot access. Important symbols are `create_packet_message()`, `bt_message_packet_beginning_create*()`, `bt_message_packet_end_create*()`, recycle/destroy helpers, and the validation macros checking stream-class packet clock-snapshot capabilities. Dependencies: packet/stream/stream-class internals, graph pools, clock snapshots, and object refcounting; integration role is to materialize packet lifecycle edges in the graph with optional default clock snapshots. Risks/study notes: `need_cs` derives from which pool is used, so mixing begin/end pools would silently break invariants; packet ref ownership and `msg->graph` nulling during recycle are critical.
