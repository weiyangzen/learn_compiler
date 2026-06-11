# Research: sources/babeltrace/src/lib/trace-ir/stream.h

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/stream.h`
Defines the in-memory `struct bt_stream`: shared base object, owned `user_attributes`, owned `class`, optional `name`, numeric `id`, packet pool, and `frozen` bit. `bt_stream_freeze` is a dev-mode-only macro wrapper around `_bt_stream_freeze()`, and `bt_stream_borrow_trace_inline()` derives the owning trace through the parent object link. Study note: trace ownership is encoded through the generic object parent mechanism, not a dedicated field.
