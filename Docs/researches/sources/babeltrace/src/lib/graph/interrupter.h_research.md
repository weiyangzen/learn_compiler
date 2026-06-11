# Research: sources/babeltrace/src/lib/graph/interrupter.h

Source group: `group-000023-69182f8bc7ae`
Grouped report: `Docs/researches/groups/group-000023-69182f8bc7ae_research.md`

## `sources/babeltrace/src/lib/graph/interrupter.h`
Defines `struct bt_interrupter` and the inline helper `bt_interrupter_array_any_is_set()` for graph-wide interruption checks. It is a tiny but central dependency of `graph.c` and `iterator.c`, where “interrupted” becomes a normal non-error control path. Study note: the array helper short-circuits on the first set flag, so ordering of interrupters has no semantic weight.
