# Research: sources/babeltrace/src/lib/trace-ir/trace-class.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/trace-class.c`
Implements `bt_trace_class` creation, destruction listeners, stream-class lookup, automatic stream-class-ID policy, user attributes, and ref helpers. It pulls the graph MIP version from the owning component graph, allocates `GPtrArray` storage for stream classes, and uses destruction listeners with refcount guards plus temporary error preservation/restoration. Risks/notes: listener “slot reuse” uses `g_array_insert_val()` after finding a null slot, which shifts later entries and can invalidate existing listener IDs; freeze only flips a flag, so mutability rules are enforced by callers/assertions elsewhere.
