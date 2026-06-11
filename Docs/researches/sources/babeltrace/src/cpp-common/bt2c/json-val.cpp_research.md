# Research: sources/babeltrace/src/cpp-common/bt2c/json-val.cpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/json-val.cpp`
- Purpose: implements dynamic dispatch, constructors, debug validation, and factories for the immutable JSON AST.
- Important symbols: `JsonVal::as*()`, `JsonVal::accept()`, `JsonNullVal`, `JsonArrayVal`, `JsonObjVal`, `createJsonVal(...)` overloads.
- Dependencies/integration: paired with `json-val.hpp`; uses `BT_ASSERT_DBG` and `std::make_unique`.
- Risks/study notes: debug-only `valsNotNull()` checks ensure compound containers do not contain null child pointers; object values store children in `unordered_map`, so source order is not preserved.
