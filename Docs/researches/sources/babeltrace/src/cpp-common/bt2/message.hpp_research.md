# Research: sources/babeltrace/src/cpp-common/bt2/message.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/message.hpp`
- Purpose: large typed wrapper family for Babeltrace messages, including base message classification and per-message-type accessors/mutators.
- Important symbols: `WISE_ENUM_CLASS(MessageType, ...)`; `CommonMessage`; specialized wrappers for stream begin/end, packet begin/end, event, discarded events/packets, and message-iterator inactivity; shared types via `SharedMessage`.
- Dependencies/integration: depends on `BorrowedObject`, `SharedObject`, `OptionalBorrowedObject`, `clock-snapshot.hpp`, and `trace-ir.hpp`; message-type wrappers expose related stream/packet/event objects and clock snapshots.
- Risks/study notes: `asStreamBeginning()`, `asEvent()`, etc. do not perform runtime validation beyond debug assertions inside derived constructors, so wrong downcasts are only caught in debug builds. Availability semantics differ by message kind: some clock snapshots are optional, others are assumed present. `count()` on discarded messages encodes “value available?” as `std::optional<std::uint64_t>` and ignores any richer error distinction from the C API.
