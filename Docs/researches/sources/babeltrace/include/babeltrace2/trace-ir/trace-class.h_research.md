# Research: sources/babeltrace/include/babeltrace2/trace-ir/trace-class.h

Source group: `group-000006-fadfb45de6bf`
Grouped report: `Docs/researches/groups/group-000006-fadfb45de6bf_research.md`

## `sources/babeltrace/include/babeltrace2/trace-ir/trace-class.h`
- Purpose: Public metadata API for trace classes, the root class for trace instances and the container of stream classes.
- Important symbols/configuration: Creation from `bt_self_component` via `bt_trace_class_create()`; stream-class enumeration/lookup; toggles for automatic stream-class IDs; user-attributes access; MIP version query `bt_trace_class_get_graph_mip_version()`; destruction listener registration/removal with listener IDs; refcount macros.
- Dependencies: Includes `babeltrace2/types.h`; depends on self-component, stream-class, value, and listener ID types.
- Integration role: Top-level schema object that scopes stream-class IDs and exposes graph/MIP context to downstream APIs.
- Risks: Frozen trace classes still allow some mutations (adding stream classes, adding listeners), so callers must distinguish “fully immutable” from Babeltrace’s narrower freeze semantics. Listener APIs require careful ID tracking. MIP-sensitive behavior is surfaced here but enforced elsewhere too.
- Study notes: This file is important for lifecycle and ownership boundaries: trace classes originate from components, can outlive some configuration phases, and control whether stream classes get explicit or automatic IDs.
