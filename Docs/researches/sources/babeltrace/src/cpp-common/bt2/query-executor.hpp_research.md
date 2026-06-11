# Research: sources/babeltrace/src/cpp-common/bt2/query-executor.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/query-executor.hpp`
- Purpose: mutable/const query executor wrapper, including factory helpers that bind a component class, object name, params, and optional method data.
- Important symbols: `CommonQueryExecutor<LibObjT>`, `QueryExecutor`, `ConstQueryExecutor`, `internal::QueryExecutorRefFuncs`, static `create(...)`, `query()`.
- Dependencies/integration: depends on component-class wrappers, values, `CStringView`, `SharedObject`, `OptionalBorrowedObject`; bridges consumer-side query execution to plugin-side `query()` handlers.
- Risks/study notes: `query()` is intentionally unavailable on `ConstQueryExecutor` via `static_assert`. `_create()` passes `queryData` through `const_cast<void *>`, so caller-owned method data must outlive executor use and match the plugin query method’s expected type.
