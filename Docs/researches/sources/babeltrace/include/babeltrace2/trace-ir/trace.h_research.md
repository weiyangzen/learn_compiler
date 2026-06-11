# Research: sources/babeltrace/include/babeltrace2/trace-ir/trace.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/trace.h`
- Purpose: Public API for trace instances, the runtime container of streams plus trace-scoped properties.
- Important symbols/configuration: Creation `bt_trace_create()` from a trace class; class and stream borrow APIs; optional namespace/name/UUID-or-UID/environment/user-attributes properties; environment entry insertion and lookup functions; destruction listener APIs; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; tied to trace class, stream, value, UUID, and listener ID abstractions.
- Integration role: Runtime root object that aggregates streams and carries trace-level metadata exported to components and message consumers.
- Risks: UUID APIs are MIP 0 only while UID/namespace are MIP 1 only; callers must branch on effective MIP. Environment values are restricted to signed integers or strings. Borrowed environment/value pointers become invalid on trace modification. Some declarations lack visible `__BT_NOEXCEPT` decoration (`bt_trace_set_uid`, `bt_trace_get_uid`), which is ABI-notable if intentional.
- Study notes: The file shows Babeltrace’s migration from UUID-based identity in MIP 0 to name+UID in MIP 1. Environment storage is intentionally narrow, unlike the more general `bt_value` user-attributes map.
