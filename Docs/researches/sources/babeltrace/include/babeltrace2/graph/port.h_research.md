# Research: sources/babeltrace/include/babeltrace2/graph/port.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/port.h`
- Purpose: public ABI for graph ports, the connection points between components.
- Important symbols: opaque `bt_port`, `bt_port_input`, `bt_port_output`; `bt_port_type`; helpers `bt_port_is_input()`/`bt_port_is_output()`; accessors for connection, owner component, name, and connection state; common and per-kind refcount APIs/macros; upcasts from specific port types to `bt_port`.
- Dependencies: `stdint.h` and `babeltrace2/types.h`; relies on opaque `bt_connection` and `bt_component`.
- Integration role: represents graph topology at runtime. Port creation is delegated to self-component APIs; this header is for inspecting and retaining ports once they exist.
- Risks: accessors mostly return borrowed references whose lifetime is tied to the port. Port names are immutable and only unique within a component/direction. `bt_port_borrow_connection_const()` may return `NULL`, so connection state must be checked.
- Study notes: this header is intentionally thin; the interesting behavior is in ownership/lifetime and in how private self-component APIs create ports.
