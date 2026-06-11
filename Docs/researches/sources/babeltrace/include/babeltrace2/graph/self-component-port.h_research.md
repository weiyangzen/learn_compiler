# Research: sources/babeltrace/include/babeltrace2/graph/self-component-port.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/self-component-port.h`
- Purpose: private port views used inside component instance methods.
- Important symbols: opaque `bt_self_component_port`, `_input`, `_output`; `bt_self_component_port_borrow_component()`; `bt_self_component_port_get_data()`; upcasts to public `bt_port`, `bt_port_input`, `bt_port_output`; upcasts from typed self ports to common `bt_self_component_port`.
- Dependencies: `babeltrace2/types.h`.
- Integration role: lets instance methods navigate from a port to its owning self component and recover per-port user data attached when the port was created.
- Risks: port user data is raw `void *` with no lifetime/type guarantees. Returned component/port pointers are borrowed and framework-owned.
- Study notes: this pairs with `self-component.h`, which is where ports are actually added and named.
