# Research: sources/babeltrace/tests/lib/test-graph-topo.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-graph-topo.cpp`
- Purpose/key symbols: Verifies graph topology callback ordering and error behavior. Main symbols are `CurrentTest`, `EventType`, `Event`, `events`, `TestSource`, `TestSink`, listener callbacks, and helpers `hasEvent()`/`eventPos()`.
- Dependencies/integration: Mixes C++ user component classes (`UserSourceComponent`, `UserSinkComponent`) with C graph listeners (`bt_graph_add_*_listener`). `graph->connectPorts()` is the integration point whose side effects are observed.
- Risks/study notes: Important for ordering guarantees: graph port-added listeners can fire around component `_inputPortConnected`/`_outputPortConnected` hooks, and a source may add a new port from inside a connection callback. Error tests confirm partial callback execution before exceptions propagate.
