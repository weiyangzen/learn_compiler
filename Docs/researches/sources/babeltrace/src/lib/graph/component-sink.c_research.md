# Research: sources/babeltrace/src/lib/graph/component-sink.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-sink.c`
Provides sink-specific wrappers for class borrowing, input-port APIs, interruption querying, and ref helpers on top of generic component behavior. It depends on `graph.c` for interruption state via `bt_graph_is_interrupted()` and on `component.c` for port management. Study note: the only sink-specific runtime behavior here is `bt_self_component_sink_is_interrupted()`, which exposes graph-level cancellation to user sink code.
