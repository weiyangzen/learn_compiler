# Research: sources/babeltrace/src/bindings/python/bt2/bt2/graph.py

Source group: `group-000008-5601e0415c19`
Grouped report: `Docs/researches/groups/group-000008-5601e0415c19_research.md`

## `sources/babeltrace/src/bindings/python/bt2/bt2/graph.py`
Purpose: high-level graph orchestration API for creating graphs, adding components, connecting ports, running, and interrupt integration. Important symbols: `Graph`, `_graph_port_added_listener_from_native()`, `add_component()`, `connect_ports()`, `add_port_added_listener()`, `run_once()`, `run()`, `add_interrupter()`, `default_interrupter`. Dependencies/integration: ties together `mip`, `component`, `port`, `connection`, `logging`, `interrupter`, `value`, and `native_bt` graph APIs. Risks/study notes: `add_component()` supports both wrapped native classes and Python user subclasses, validates MIP/version and `obj` legality, and keeps listener partials alive to prevent callback collection; overloads are for typing only, runtime dispatch is manual and order-sensitive.
