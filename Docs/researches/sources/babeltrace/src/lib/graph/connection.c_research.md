# Research: sources/babeltrace/src/lib/graph/connection.c

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/connection.c`
Implements graph connections as parent-owned objects holding weak upstream/downstream ports plus a weak array of message iterators created on the connection. Key behavior is `bt_connection_create()`, `bt_connection_end()`, `try_remove_connection_from_graph()`, and `bt_connection_remove_iterator()`: together they disconnect ports, finalize iterators before upstream component teardown, and remove dead connections from the graph when only the parent still knows them. Risks/study notes: destruction order is subtle and deliberately tied to graph ownership semantics, and all safety depends on the graph outliving connected components/ports as documented in `connection.h`.
