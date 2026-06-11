# Research: sources/babeltrace/src/lib/graph/graph.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/graph.c`
This is the orchestration layer: graph creation/destruction, component insertion, port connection, configuration, run/run-once consumption scheduling, simple-sink injection, interrupter registration, listener notification, and environment-driven component log-level overrides via `LIBBABELTRACE2_FORCE_COMPONENT_LOG_LEVEL`. It depends on nearly every graph submodule plus message pools for event/packet messages; integration-wise it is the state machine that moves a graph from `CONFIGURING` to `CONFIGURED`, then drives sink consumption round-robin through `sinks_to_consume`. Risks/study notes: failures generally mark the graph `FAULTY`, sink `graph_is_configured` callbacks only run once per sink instance, and all four listener-registration functions check `if (listener_id)` before writing `*out_listener_id`, which means caller-provided storage is skipped for ID `0` and the null check is on the wrong variable.
