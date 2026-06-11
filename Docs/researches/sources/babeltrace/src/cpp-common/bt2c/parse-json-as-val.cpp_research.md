# Research: sources/babeltrace/src/cpp-common/bt2c/parse-json-as-val.cpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/parse-json-as-val.cpp`
- Purpose: listener-based JSON parser adapter that builds a full `JsonVal` tree.
- Important symbols: private `JsonValBuilder`, `_StackFrame`, `onArrayBegin/onArrayEnd`, `onObjKey`, `_handleVal()`, public `parseJson(...)`.
- Dependencies/integration: sits on top of the streaming `parseJson(..., listener, ...)` API and the `createJsonVal(...)` factory set.
- Risks/study notes: visible bug risk: `StrScanner::loc()` already includes `baseOffset`, and `_handleVal()` adds `_mBaseOffset` again when constructing `TextLoc`, so offsets appear double-shifted. Stack discipline is otherwise straightforward for nested arrays/objects.
