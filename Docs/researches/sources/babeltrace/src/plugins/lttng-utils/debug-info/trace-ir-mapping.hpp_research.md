# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.hpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-mapping.hpp`
Purpose: declares the mapping layer that relates input Babeltrace Trace IR objects to cloned output objects for the `debug-info` filter.

Important symbols/configuration: `debug_info_trace_ir_mapping_status` currently exposes only `OK` and `MEMORY_ERROR`; `field_class_resolving_context` holds weak pointers to root field classes needed to resolve dynamic-array/variant selector paths; `trace_ir_metadata_maps` tracks trace-class-level clones (`stream_class_map`, `event_class_map`, `field_class_map`, `clock_class_map`); `trace_ir_data_maps` tracks runtime object clones (`stream_map`, `packet_map`); `trace_ir_maps` owns both top-level hash tables and the injected debug-info field name.

Dependencies: GLib `GHashTable`, Babeltrace2 object model/types, `BT_ASSERT`, and out-of-line constructors/destructors declared here and implemented elsewhere.

Integration role: central contract between metadata-copy code and runtime data-copy code; the inline `borrow_*` helpers lazily create per-trace/per-trace-class map bundles from input objects.

Risks: hash keys are weak upstream addresses, so lifetime management must stay aligned with destruction listeners; lazy creation happens inside lookup helpers, so callers must expect allocation during “borrow”; the inline helpers assume stream/packet/event ownership relations are intact.

Study notes: this header defines the ownership model of the whole debug-info filter; understanding `metadata_maps` vs `data_maps` is the key to reading the copy implementation.
