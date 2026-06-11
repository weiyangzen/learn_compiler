# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.hpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.hpp`
Purpose: internal declarations for low-level field-class copy creation/fill routines.

Important symbols/configuration: `create_field_class_copy_internal()` builds bare cloned field classes; `copy_field_class_content_internal()` populates their properties and nested members/options.

Dependencies: Babeltrace2 and `trace-ir-mapping.hpp`.

Integration role: private bridge used by higher-level metadata-copy code; separates skeletal object creation from content copying.

Risks: because the API is intentionally low-level, callers must preserve ordering and map invariants themselves.

Study notes: this header marks the field-class-copy layer as an implementation detail; the public wrappers live in `trace-ir-metadata-copy.hpp`.
