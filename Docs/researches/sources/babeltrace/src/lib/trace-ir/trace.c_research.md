# Research: sources/babeltrace/src/lib/trace-ir/trace.c

Source group: `group-000026-e62fa3f5f22e`
Grouped report: `Docs/researches/groups/group-000026-e62fa3f5f22e_research.md`

## `sources/babeltrace/src/lib/trace-ir/trace.c`
Implements `bt_trace` lifecycle plus namespace/name/UUID-or-UID/environment/stream/destruction-listener APIs. `bt_trace_create()` wires owned containers (`streams`, `environment`, per-stream-class stream-count hash table, listener array), keeps a ref to the trace class, and `bt_trace_add_stream()` both parents the stream and freezes the trace while updating the per-stream-class auto-ID counter. Risks/notes: environment entries become individually frozen after insertion; `bt_trace` destruction listener slot reuse has the same `g_array_insert_val()` ID-shift risk as trace classes; MIP version gates UUID vs UID behavior and namespace availability.
