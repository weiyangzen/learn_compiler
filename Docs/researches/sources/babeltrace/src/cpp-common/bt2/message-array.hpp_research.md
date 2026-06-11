# Research: sources/babeltrace/src/cpp-common/bt2/message-array.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/message-array.hpp`
- Purpose: RAII owner for `bt_message_array_const`, covering both “existing filled array” and “empty array to populate” callback patterns.
- Important symbols: `ConstMessageArray`, `ConstMessageArrayIterator`, `wrapExisting()`, `wrapEmpty()`, `append()`, `release()`, iterator support, destructor calling `_putMsgRefs()`.
- Dependencies/integration: depends on `ConstMessage`, `bt_message_put_ref`, and is used by `MessageIterator::next()` and `MsgIterClsBridge::next()`.
- Risks/study notes: ownership semantics are the main point; wrapping the same raw array twice would double-put refs. `_reset()` clears only length/capacity, not `_mLibArrayPtr`, so moved-from/released objects still retain a stale pointer and destructor calls `_putMsgRefs()` with `_mLen == 0`; that likely works in intended cases but is a subtle lifetime/UB-sensitive area. Constructor asserts `capacity > 0`, so zero-capacity arrays are unsupported in debug builds.
