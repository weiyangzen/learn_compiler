# Research: sources/babeltrace/src/cpp-common/bt2/wrap.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2/wrap.hpp`
- Purpose: overload set of `bt2::wrap()`/`wrapOptional()` to turn raw libbabeltrace2 pointers into C++ wrapper objects with minimal ceremony.
- Important symbols: many `wrap()` overloads for graph, trace IR, fields, messages, values, self-component types; `wrapOptional()` returns `OptionalBorrowedObject<T>`.
- Dependencies/integration: central adapter header that depends on nearly all wrapper headers, especially `value.hpp`, `trace-ir.hpp`, `field.hpp`, `message.hpp`, and self-component wrappers.
- Risks/study notes: this file is synchronization-heavy API glue; every new wrapper type likely needs matching overloads here. Some optional self-component-class overloads normalize subtype pointers through C conversion helpers instead of direct wrapping.
