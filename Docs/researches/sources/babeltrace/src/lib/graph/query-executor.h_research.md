# Research: sources/babeltrace/src/lib/graph/query-executor.h

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/query-executor.h`
Purpose: defines the private state held by a query executor. Important fields are the owned `interrupters` array, `default_interrupter`, `comp_cls`, `params`, opaque `method_data`, and `log_level`. Integration role: consumed by query dispatch and lifecycle management; risk is that ownership is mixed between raw pointers, `GString`, and refcounted objects, so destroy ordering matters.
