# Research: sources/babeltrace/src/cpp-common/bt2/self-message-iterator.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/self-message-iterator.hpp`
- Purpose: self-side message iterator wrapper for upstream iterator creation, interruption checks, attached component/port access, user data, and message object creation.
- Important symbols: `SelfMessageIterator`, `createMessageIterator(...)`, `component()`, `port()`, `isInterrupted()`, `graphMipVersion()`, `data()`, and a large set of `create*Message(...)` factories.
- Dependencies/integration: depends on `MessageIterator`, self-component ports, message wrappers, and trace IR types such as `ConstStream`, `ConstPacket`, `ConstEventClass`, `ConstClockClass`.
- Risks/study notes: nearly every create method treats null returns as memory errors only; if the C API had richer failure modes, they are not surfaced here. One overload, `createDiscardedEventsMessage(const ConstStream stream)`, is non-`const` while adjacent factory methods are `const`, which looks inconsistent.
