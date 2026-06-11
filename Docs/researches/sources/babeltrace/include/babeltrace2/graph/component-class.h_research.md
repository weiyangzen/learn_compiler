# Research: sources/babeltrace/include/babeltrace2/graph/component-class.h

Source group: `group-000001-6cdc80a75dca`
Grouped report: `Docs/researches/groups/group-000001-6cdc80a75dca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/component-class.h`
Purpose: read-only public API for inspecting and managing references to component classes. Important symbols: opaque source/filter/sink/common component-class types, `bt_component_class_type`, type query helpers, property getters (`name`, `description`, `help`), common and per-subtype refcount functions/macros, and const upcast helpers. Dependencies: `types.h` and internal inclusion via `babeltrace.h`. Integration role: stable consumer-facing surface for handling component classes obtained from plugins or created programmatically. Risks/study notes: API splits mutable creation-time concerns into `component-class-dev.h`; users need to distinguish shared-object refcount rules here from unique-object patterns elsewhere.
