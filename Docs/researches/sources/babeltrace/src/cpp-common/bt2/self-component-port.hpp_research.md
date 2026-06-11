# Research: sources/babeltrace/src/cpp-common/bt2/self-component-port.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/self-component-port.hpp`
- Purpose: large self-component wrapper layer covering components, typed port collections, specific source/filter/sink behaviors, and self-port introspection.
- Important symbols: `SelfComponent`, `SelfSourceComponent`, `SelfFilterComponent`, `SelfSinkComponent`, `SelfComponentPorts`, `SelfComponentPort`, `SelfComponentInputPort`, `SelfComponentOutputPort`; internal specs for port counts/lookups and self-port conversion.
- Dependencies/integration: depends on component/port/message-iterator wrappers, logging, and trace/clock creation; this is the operational API used by plugin implementations and bridge callbacks.
- Risks/study notes: `data<T>()` and `data(T&)` are unchecked `void*` casts/storage and therefore type/lifetime sensitive. `SelfComponentPorts::operator[]` returns a concrete `Port`, not an optional wrapper, even for name lookups that may fail in C, so null-wrapping is possible if callers do not validate upstream. `front()`/`back()` assume non-empty port sets.
