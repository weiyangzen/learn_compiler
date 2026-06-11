# Research: sources/babeltrace/src/lib/graph/query-executor.c

Source group: `group-000024-caf229d29fda`
Grouped report: `Docs/researches/groups/group-000024-caf229d29fda_research.md`

## `sources/babeltrace/src/lib/graph/query-executor.c`
Purpose: provides the object used to execute component-class query methods with parameters, logging level, and interruption support. Important symbols are `bt_query_executor_create*_...()`, `bt_query_executor_query()`, interrupter registration/query APIs, and the dispatch to source/filter/sink `query` methods. Dependencies: component-class method tables, `bt_interrupter`, value objects, and the shared object system; integration role is an API façade over user plugin query callbacks. Risks/study notes: interruption is checked only before dispatch, not mid-callback, so long-running user queries must cooperatively observe interrupters; `BT_FUNC_STATUS_AGAIN` doubles as interruption and nonblocking-style signal.
