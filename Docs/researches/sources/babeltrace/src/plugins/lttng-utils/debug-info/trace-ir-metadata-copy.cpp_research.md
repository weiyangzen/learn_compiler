# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.cpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.cpp`
Purpose: copies trace-class, stream-class, event-class, clock-class, and selected field-class metadata from input IR to output IR, injecting a `debug_info` structure when the common context is compatible.

Important symbols/configuration: `copy_trace_class_content()`, `copy_stream_class_content()`, `copy_event_class_content()` are the main entry points; `copy_clock_class_content()` handles MIP-conditional properties like UUID vs namespace/UID/origin metadata; `copy_event_common_context_field_class_content()` appends `debug_info_fc_name` with `bin`, `func`, and `src` string members when `is_event_common_ctx_dbg_info_compatible()` returns true.

Dependencies: relies on mapping helpers from `trace-ir-mapping.hpp`, field-class copy internals from `trace-ir-metadata-field-class-copy.hpp`, compatibility check from `utils.hpp`, and Babeltrace2 setters/getters/status enums. Logging macros are used heavily for error propagation.

Integration role: this is the semantic copy layer used when new mapped metadata objects are created; it preserves most original metadata while deliberately not copying some identifiers (`stream class UID`, `event class UID`) because the trace is being modified.

Risks: behavior branches on graph MIP version, so compatibility bugs can surface if MIP 0/1 differences are mishandled; common-context mutation is special-cased here instead of abstracted, which is called out by the in-code TODO; on append/set failures, partially constructed output objects depend on external cleanup.

Study notes: the code treats user attributes as safely reusable frozen values; pay attention to where field-class resolving context is populated before copying nested field classes, because dynamic references depend on that setup.
