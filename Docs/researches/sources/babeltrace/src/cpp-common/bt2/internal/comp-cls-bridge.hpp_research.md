# Research: sources/babeltrace/src/cpp-common/bt2/internal/comp-cls-bridge.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/internal/comp-cls-bridge.hpp`
- Purpose: adapter layer from C plugin/component/message-iterator callbacks to user-defined C++ classes, converting exceptions into Babeltrace status codes.
- Important symbols: `CompClsBridge`, `CompClsBridgeWithInputPorts`, `CompClsBridgeWithOutputPorts`, `SrcCompClsBridge`, `FltCompClsBridge`, `SinkCompClsBridge`, `MsgIterClsBridge`; log helpers `unhandledExcLogStr()` and `unhandledExcLogTag()`.
- Dependencies/integration: central bridge for `plugin-dev.hpp`; depends on self-component wrappers, query executor wrappers, integer range sets, logging, values, and message-array/message-iterator wrappers. It stores user objects via `selfComp.data(*comp)` / `selfMsgIter.data(*msgIter)`.
- Risks/study notes: uses raw `new`/`delete` and unchecked `data<T>()` casting, so stored type/lifetime must match exactly; unknown exceptions are reduced to warning logs and generic error statuses; user component/message iterator classes must conform to the expected constructor/static-method/member-method shape implied by each bridge method.
