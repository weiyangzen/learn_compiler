# Research: sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.cpp

Source group: `group-000036-c57da8fadefb`
Grouped report: `Docs/researches/groups/group-000036-c57da8fadefb_research.md`

## `sources/babeltrace/src/plugins/lttng-utils/debug-info/trace-ir-metadata-field-class-copy.cpp`
Purpose: implements deep cloning of Babeltrace field classes, including structures, arrays, options, variants, enumerations, blobs, and MIP-specific selector/length references.

Important symbols/configuration: `walk_field_path()` and `resolve_field_path_to_field_class()` resolve MIP 0 selector/length paths against `field_class_resolving_context`; `create_field_class_copy_internal()` creates skeletal output field classes and immediately inserts them into `field_class_map`; `copy_field_class_content_internal()` fills in type-specific properties; helper families handle each field-class type, with MIP-split creation for options/dynamic arrays/variants.

Dependencies: Babeltrace2 field-class APIs, GLib hash table lookups for previously cloned selector/length field classes, metadata-copy wrapper header, and `bt_common_abort()` for impossible states.

Integration role: foundational copier used by stream/event metadata copy code; its early insertion into `field_class_map` enables later resolution of self-referential structures such as variants and dynamic arrays.

Risks: correctness depends on copying order and on `field_class_map` being populated before selector/length resolution; unsupported or unexpected field types abort the process; several paths assert the selector/length target was already cloned, so broken resolving context setup becomes a hard failure; reference cleanup is manual and unevenly distributed across branches.

Study notes: this file is where Babeltrace MIP 0 field paths transition to MIP 1+ field locations; studying the `create_*_mip_0` vs `*_mip_1_plus` helpers clarifies compatibility handling.
