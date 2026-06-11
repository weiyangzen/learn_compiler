# Research: sources/babeltrace/include/babeltrace2/graph/query-executor.h

Source group: `group-000003-a0e5401589ca`
Grouped report: `Docs/researches/groups/group-000003-a0e5401589ca_research.md`

## `sources/babeltrace/include/babeltrace2/graph/query-executor.h`
- Purpose: public ABI for running component-class query operations outside normal message flow.
- Important symbols: opaque `bt_query_executor`; constructors `bt_query_executor_create()` and `_create_with_method_data()`; `bt_query_executor_query_status`; `bt_query_executor_query()`; logging-level setter/getter; interrupter APIs `bt_query_executor_add_interrupter()`, `bt_query_executor_borrow_default_interrupter()`, `bt_query_executor_is_interrupted()`; refcount macros.
- Dependencies: `babeltrace2/types.h` and `babeltrace2/logging.h`; uses `bt_component_class`, `bt_value`, `bt_interrupter`, and status macros from the common ABI.
- Integration role: supports component-defined object discovery/introspection with immutable target object name, immutable params, optional raw method data, and mutable per-query logging/interruption state.
- Risks: callers must handle `AGAIN` and `UNKNOWN_OBJECT` as first-class outcomes. `params` may be `NULL` and then become `bt_value_null`. `method_data` is an untyped raw pointer with no ownership semantics here. Interrupters should be attached before starting a query.
- Study notes: the executor’s “stateful shell around one query” model is the key concept. Query methods see the executor indirectly through the private-query-executor upcast path.
