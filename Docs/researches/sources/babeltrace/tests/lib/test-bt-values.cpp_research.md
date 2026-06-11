# Research: sources/babeltrace/tests/lib/test-bt-values.cpp

Source group: `group-000041-a8e54896d806`
Grouped report: `Docs/researches/groups/group-000041-a8e54896d806_research.md`

## `sources/babeltrace/tests/lib/test-bt-values.cpp`
- Purpose/key symbols: Catch2 coverage for the C++ `bt2::Value` wrappers: `NullValue`, scalar value types, `StringValue`, `ArrayValue`, `MapValue`, `createValue()`, equality operators, and deep `copy()`. Helpers `testScalarValue()` and `testScalarValueEquality()` remove repetition across scalar types.
- Dependencies/integration: Exercises both high-level wrappers from `cpp-common/bt2/value.hpp` and low-level C APIs like `bt_value_array_set_element_by_index()` and `bt_value_map_extend()`, so it validates wrapper/C API interop and ownership bridging through `libObjPtr()`.
- Risks/study notes: Assertions emphasize type tags, mutation, container insertion/overwrite, iteration (`MapValue::forEach()`), and deep-copy identity separation. Good file to study wrapper ergonomics and reference semantics, but it only checks visible behaviors, not failure paths or allocator edge cases.
