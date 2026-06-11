# Research: sources/babeltrace/src/lib/graph/graph.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/graph.h`
Defines the graph object layout, configuration-state enum, listener arrays, interrupter set, sink queue, and message/object-pool storage, plus helpers like `bt_graph_set_can_consume()` and `bt_graph_make_faulty()`. It is the private contract shared by components, connections, iterators, and message creation, especially via parent ownership and configuration-state checks. Study note: `can_consume` and `config_state` are separate controls; many APIs temporarily clear the former while keeping the latter in configuring/configured/faulty states.
