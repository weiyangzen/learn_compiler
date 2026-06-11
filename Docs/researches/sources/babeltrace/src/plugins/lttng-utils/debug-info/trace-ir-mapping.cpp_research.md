# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.cpp

Source group: `group-000035-9448c09a59f9`
Grouped report: `Docs/researches/groups/group-000035-9448c09a59f9_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.cpp`
- Purpose: builds and maintains the metadata/data mapping layer between input Trace IR objects and the duplicated output Trace IR graph used by the debug-info filter.
- Important symbols/config: separate mapping domains exist for metadata (`trace_ir_metadata_maps`: trace class, stream class, event class, field class, clock class) and runtime data (`trace_ir_data_maps`: trace, stream, packet); creation helpers progressively materialize mapped trace classes, traces, streams, event classes, and packets on demand.
- Dependencies/integration: uses GLib hash tables, Babeltrace destruction listeners, `trace-ir-data-copy`, and metadata-copy helpers to keep output objects synchronized with input lifetimes.
- Risks/study notes: several creators insert newly allocated mapped objects into hash tables before the subsequent copy step succeeds; on copy failure they return `nullptr` without removing the inserted object, so partially initialized mappings can remain cached; listeners remove per-trace/per-trace-class map entries automatically, which is central to avoiding stale object references during iterator reuse.
