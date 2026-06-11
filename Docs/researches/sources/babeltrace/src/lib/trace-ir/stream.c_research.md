# Research: sources/babeltrace/src/lib/trace-ir/stream.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/stream.c`
Implements `bt_stream` lifecycle and public accessors/mutators: `bt_stream_create[_with_id]()`, `bt_stream_set_name()`, user-attribute setters, and ref helpers. Creation depends on `bt_trace_add_stream()` and `bt_trace_get_automatic_stream_id()`, enforces same trace class and per-stream-class ID uniqueness, initializes a packet object pool with `bt_packet_new`/`bt_packet_destroy`, and freezes the stream class after attachment. Risks/notes: trace freezing happens as a side effect of adding a stream; uniqueness is only within a given stream class; `bt_stream_get_id()` uses `BT_ASSERT_PRE_DEV_SC_NON_NULL(stream)` which looks like a likely assertion-macro typo.
