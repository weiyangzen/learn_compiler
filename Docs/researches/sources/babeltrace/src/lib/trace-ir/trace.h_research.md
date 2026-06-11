# Research: sources/babeltrace/src/lib/trace-ir/trace.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/trace.h`
Defines `struct bt_trace`: shared base, owned `user_attributes`, owned trace class, optional namespace/name, a MIP-dependent `uid_or_uuid` union, environment value object, stream array, per-stream-class stream-count hash table, listeners, and `frozen`. Exposes internal helpers `bt_trace_add_stream()` and `bt_trace_get_automatic_stream_id()` plus the dev-mode freeze macro. Study note: automatic stream IDs are tracked per stream class within one trace, not globally.
