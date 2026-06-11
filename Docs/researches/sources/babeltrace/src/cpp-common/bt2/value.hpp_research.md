# Research: sources/babeltrace/src/cpp-common/bt2/value.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2/value.hpp`
- Purpose: main C++ wrapper layer for `bt_value` and its concrete Babeltrace value kinds; exposes borrowing/shared ownership, typed accessors, mutation helpers, and container utilities.
- Important symbols: `SharedValue`, `ValueType` (`WISE_ENUM_CLASS`), `CommonValue`, `Common*Value` specializations for null/bool/int/real/string/array/map, `CommonValueRawValueProxy`, `createValue()` overloads.
- Dependencies/integration: built on `BorrowedObject`, `SharedObject`, `OptionalBorrowedObject`, `BorrowedObjectIterator`, `raw-value-proxy.hpp`, `bt2c::CStringView`, and libbabeltrace2 C APIs like `bt_value_*`.
- Risks/study notes: most type safety is enforced with `BT_ASSERT_DBG`, so wrong `as*()` usage is debug-only checked; mutable methods use `static_assert` against `const` wrappers; map `forEach()` converts any user exception into generic `Error`; `copy()`, string set/append/insert paths surface memory pressure as `MemoryError`.
