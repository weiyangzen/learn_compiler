# Research: sources/babeltrace/src/cpp-common/bt2c/fmt.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/fmt.hpp`
- Purpose: central `{fmt}` custom formatting hooks for wise enums, UUIDs, and Babeltrace values.
- Important symbols: `format_as()` for wise enums in both `bt2` and `bt2c`, `format_as(const bt2::ConstValue)`, `format_as(UuidView)`.
- Dependencies/integration: relies on `wise_enum::to_string`, `value.hpp`, and recursive traversal of `ConstValue` arrays/maps.
- Risks/study notes: `ConstValue` formatting is JSON-like but not guaranteed stable for maps because iteration order depends on underlying map; deeply nested values recurse through wrapper APIs and could be expensive.
