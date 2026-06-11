# Research: sources/babeltrace/include/babeltrace2/graph/self-component.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/self-component.h`
- Purpose: main private API for component instances inside initialization and connection callbacks.
- Important symbols: self component/source/filter/sink and configuration opaque types; `bt_self_component_add_port_status`; add-port APIs for source/filter/sink; borrow-port-by-index and borrow-port-by-name APIs; component user-data setters/getters; `bt_self_component_get_graph_mip_version()`; `bt_self_component_sink_is_interrupted()`; upcasts to public/self-common component types.
- Dependencies: `babeltrace2/types.h`; documented against public component port-count APIs.
- Integration role: this is the operational surface for building component topology, attaching component/port-local state, and adapting behavior to graph MIP version and sink interruption.
- Risks: port addition is restricted to specific lifecycle callbacks, and names must be unique per component/direction. User data is untyped. All port borrows are non-owning. The exposed MIP version implies components must gate newer features themselves.
- Study notes: the configuration opaque types are declared here but not manipulated here, so more configuration surface likely lives in adjacent headers. This file is central for understanding component-instance lifecycle constraints.
