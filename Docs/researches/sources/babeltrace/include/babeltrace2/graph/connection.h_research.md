# Research: sources/babeltrace/include/babeltrace2/graph/connection.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/connection.h`

- Purpose: public API for a graph connection, modeled as a shared object linking one output port to one input port.
- Important symbols:
  - Opaque type: `bt_connection`.
  - Port access: `bt_connection_borrow_downstream_port_const()` and `bt_connection_borrow_upstream_port_const()`.
  - Lifetime helpers: `bt_connection_get_ref()`, `bt_connection_put_ref()`, `BT_CONNECTION_PUT_REF_AND_RESET`, `BT_CONNECTION_MOVE_REF`.
- Dependencies/configuration:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Only includes `types.h`, so most structural coupling is through opaque types already declared there.
- Integration role: represents the runtime edge object produced by `bt_graph_connect_ports()` in `graph.h`; consumers can inspect endpoints but not mutate the link.
- Risks:
  - Endpoint access is borrowed-only; users must not outlive the connection/owning graph.
  - No mutation API exists here, so any code expecting reconnection/disconnection support is incompatible with this contract.
  - Macros again assume simple assignable expressions.
- Study notes:
  - This header is intentionally narrow: topology creation lives in `graph.h`, port semantics elsewhere.
  - The absence of setters reinforces the documented graph immutability once configured.
