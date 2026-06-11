# Research: sources/babeltrace/src/cpp-common/bt2/trace-ir.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/trace-ir.hpp`
- Purpose: major wrapper layer for visible trace IR objects: events, packets, streams, traces, event classes, stream classes, and trace classes, with mutable/const specializations unified through templates.
- Important symbols: internal `*Spec` traits per lib type, refcount func structs, and wrapper families `CommonEvent`, `CommonPacket`, `CommonStream`, `CommonTrace`, `CommonEventClass`, `CommonStreamClass`, `CommonTraceClass`; visible enums include `EventClassLogLevel`.
- Dependencies/integration: depends on field/clock/value/location wrappers, `SharedObject`, `OptionalBorrowedObject`, and `internal::DepType` aliases. It is the core object model used by message wrappers, self-component APIs, and plugin-side trace construction.
- Risks/study notes: the file makes heavy use of `static_assert(!std::is_const_v<LibObjT>)` to block mutation on const wrappers, and often treats null returns as `MemoryError` via `validateCreatedObjPtr()`. Many setters only special-case memory errors and otherwise assume success or assert, so unexpected C statuses may abort instead of surfacing richer diagnostics. Returned borrowed subobjects always depend on parent lifetime, and optionality varies carefully by concept: packet/context/user-attributes/clock-class presence is explicit in some places and assumed in others.
