# Research: sources/babeltrace/include/babeltrace2/graph/self-component-class.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/self-component-class.h`
- Purpose: private “self” views of component classes for class methods.
- Important symbols: opaque `bt_self_component_class` plus source/filter/sink specializations; upcasts to public `bt_component_class*` variants; upcasts from source/filter/sink self types to the common self-component-class type.
- Dependencies: `babeltrace2/types.h` and upcast macros.
- Integration role: enforces method-context typing while still letting class-method code call public read-only component-class APIs after upcasting.
- Risks: there is no stateful API here beyond type conversion; if a class method needs more behavior, it must come from other headers after upcasting.
- Study notes: this is a boundary-definition header more than a feature header; it clarifies the separation between class-method context and instance-method context.
