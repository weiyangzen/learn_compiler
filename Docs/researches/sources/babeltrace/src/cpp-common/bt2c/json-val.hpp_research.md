# Research: sources/babeltrace/src/cpp-common/bt2c/json-val.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/json-val.hpp`
- Purpose: declares the immutable JSON AST, visitor interface, typed accessors, and creation helpers.
- Important symbols: `JsonValType`, `JsonValVisitor`, abstract `JsonVal`, `JsonScalarVal`, `JsonCompoundVal`, `JsonArrayVal`, `JsonObjVal`, `createJsonVal(...)`.
- Dependencies/integration: uses `TextLoc` for precise source provenance and `std::unique_ptr<const JsonVal>` for tree ownership.
- Risks/study notes: `JsonObjVal::val<T>()`/`rawVal()` rely on caller knowing the concrete type and use `static_cast`; `rawVal(key, const char*)` returns a borrowed `c_str()` pointer tied to AST lifetime; deleted copy/move on `JsonVal` keeps interface simple but forces heap ownership.
