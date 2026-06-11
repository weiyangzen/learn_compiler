# Research: sources/babeltrace/src/cpp-common/bt2/message-iterator.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/message-iterator.hpp`
- Purpose: borrowed/shared wrapper around `bt_message_iterator`, translating C statuses into C++ return values or exceptions.
- Important symbols: `internal::MessageIteratorRefFuncs`, `MessageIterator::Shared`, `next()`, seek capability/movement methods, `component()`, `canSeekForward()`, `shared()`.
- Dependencies/integration: uses `ConstMessageArray`, `ConstComponent`, `SharedObject`, and exception types from `exc.hpp`; consumer-side counterpart to `SelfMessageIterator`.
- Risks/study notes: `next()` returns `std::optional<ConstMessageArray>` where presence also transfers message ownership; unexpected C enum values abort via `bt_common_abort()`, so the wrapper assumes C API exhaustiveness.
