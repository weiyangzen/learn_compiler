# Research: sources/babeltrace/include/babeltrace2/graph/private-query-executor.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/private-query-executor.h`
- Purpose: exposes the private query-executor type seen by component-class query methods.
- Important symbols: opaque `bt_private_query_executor`; single helper `bt_private_query_executor_as_query_executor_const()`.
- Dependencies: `babeltrace2/types.h` and the `__BT_UPCAST_CONST` macro infrastructure.
- Integration role: preserves method-specific private typing while allowing query methods to inspect the public, const query-executor view.
- Risks: the API is deliberately minimal; query methods should not assume mutability or ownership control through this handle.
- Study notes: use this together with `query-executor.h`; the private header exists mostly to bridge method signatures to the public read-only executor API.
