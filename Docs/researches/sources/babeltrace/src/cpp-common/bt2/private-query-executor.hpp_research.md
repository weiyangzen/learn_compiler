# Research: sources/babeltrace/src/cpp-common/bt2/private-query-executor.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/private-query-executor.hpp`
- Purpose: borrowed wrapper over `bt_private_query_executor` for component-side query handlers.
- Important symbols: `PrivateQueryExecutor::loggingLevel()` and `isInterrupted()`.
- Dependencies/integration: converts the private executor to a const public executor internally to reuse query-executor C API calls; used by `CompClsBridge::query`.
- Risks/study notes: minimal surface area; interruption and logging-level inspection are read-only convenience methods.
