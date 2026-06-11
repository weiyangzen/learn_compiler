# Research: sources/babeltrace/src/lib/graph/component-sink.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/component-sink.h`
Defines `struct bt_component_sink`, adding `graph_is_configured_method_called` to the shared component base, and declares `bt_component_sink_create()`. This flag is consumed by `graph.c` to ensure a sink’s `graph_is_configured` callback runs at most once during configuration. Study note: this tiny per-sink state is what differentiates sink runtime configuration from source/filter components.
