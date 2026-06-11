# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.hpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-copy.hpp`
Purpose: public declarations for metadata-copy routines used within the debug-info plugin.

Important symbols/configuration: exposes copy APIs for trace, stream, event, and field classes plus `create_field_class_copy()` and the special `copy_event_common_context_field_class_content()` hook.

Dependencies: Babeltrace2 headers and `trace-ir-mapping.hpp`.

Integration role: thin interface boundary between higher-level mapping/orchestration code and the concrete metadata-copy implementation.

Risks: no extra abstraction or ownership notes here beyond parameter naming, so correct usage depends on understanding the implementation and the mapping structs.

Study notes: use this header as the index of supported copy operations; it shows which routines are intended to be called from outside the field-class-copy implementation unit.
