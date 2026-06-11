# Research: sources/babeltrace/include/babeltrace2/graph/graph.h

Source group: `group-000002-0be9b68a4401`
Grouped report: `Docs/researches/groups/group-000002-0be9b68a4401_research.md`

## `sources/babeltrace/include/babeltrace2/graph/graph.h`

- Purpose: top-level API for constructing, configuring, running, interrupting, and observing a trace-processing graph. This is the orchestration surface for the rest of the graph subsystem.
- Important symbols/configuration:
  - Creation: `bt_graph_create(uint64_t mip_version)` binds the graph to a specific Message Interchange Protocol version and provides a default interrupter.
  - Component instantiation: `bt_graph_add_source_component*`, `bt_graph_add_filter_component*`, `bt_graph_add_sink_component*`, plus `_with_initialize_method_data` variants. These return borrowed component references and freeze component class/params on success.
  - Simple sink shortcut: `bt_graph_add_simple_sink_component()` with user callback types:
    - `bt_graph_simple_sink_component_initialize_func`
    - `bt_graph_simple_sink_component_consume_func`
    - `bt_graph_simple_sink_component_finalize_func`
  - Topology: `bt_graph_connect_ports()` returns a borrowed `bt_connection`.
  - Execution: `bt_graph_run()` and `bt_graph_run_once()`.
  - Interruption: `bt_graph_add_interrupter()` and `bt_graph_borrow_default_interrupter()`.
  - Dynamic topology listeners: four `bt_graph_add_*_port_added_listener()` APIs plus related callback/status typedefs.
  - Lifetime helpers: `bt_graph_get_ref()`, `bt_graph_put_ref()`, `BT_GRAPH_PUT_REF_AND_RESET`, `BT_GRAPH_MOVE_REF`.
- Dependencies:
  - Must be included via `<babeltrace2/babeltrace.h>`.
  - Depends on `types.h` and `logging.h`; many other graph/component/value concepts are referenced through opaque types defined elsewhere.
- Integration role:
  - Central control plane: creates runtime components from component classes, checks MIP compatibility, wires ports into connections, then drives sink consumption round-robin.
  - Coordinates with interrupters and listeners, making it the hub between static plugin/class definitions and live message iterator execution.
- Risks:
  - The API has a strong phase model: once configured by first run, components/ports can no longer be added; misuse after configuration is invalid.
  - Any error during add/connect makes the graph faulty; afterwards only refcount ops are allowed.
  - Many functions return borrowed references, not owned ones.
  - Preconditions are extensive and semantically important: unique component names, params must be map values, supported MIP range must include graph MIP, ports must be unconnected and acyclic before connection.
  - `run()` / `run_once()` use `AGAIN` both for cooperative backpressure and interruption; callers must inspect interrupter state to disambiguate.
  - Documentation text has a likely typo in run preconditions for filters (“one `iport` and one `iport` are connected”); intended meaning appears to be one input and one output port, but the note should be treated cautiously.
- Study notes:
  - The header doubles as lifecycle documentation; reading it gives the intended execution model even without implementation.
  - The simple sink API is a convenience layer that hides a sink component class behind callbacks.
  - Listener APIs matter because components may add ports during initialization or in reaction to connections.
