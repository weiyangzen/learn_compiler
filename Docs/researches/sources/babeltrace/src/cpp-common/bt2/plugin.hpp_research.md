# Research: sources/babeltrace/src/cpp-common/bt2/plugin.hpp

Source group: `group-000013-a9f94ea7801e`
Grouped report: `Docs/researches/groups/group-000013-a9f94ea7801e_research.md`

## `sources/babeltrace/src/cpp-common/bt2/plugin.hpp`
- Purpose: wrappers for plugins and their source/filter/sink component-class collections.
- Important symbols: `ConstPluginComponentClasses<...>`, internal function-spec structs for source/filter/sink component classes, `ConstPlugin`, nested `Version`, and accessors like `sourceComponentClasses()`.
- Dependencies/integration: relies on `component-class.hpp`, `BorrowedObjectIterator`, `CStringView`, `OptionalBorrowedObject`, and `SharedObject`; used after plugin discovery.
- Risks/study notes: collection typedefs are misspelled as `SourceComponementClasses`/`FilterComponementClasses`/`SinkComponementClasses`, which is harmless ABI-wise but noisy for API consumers. Name lookup returns optional wrappers, while index lookup assumes valid indices.
