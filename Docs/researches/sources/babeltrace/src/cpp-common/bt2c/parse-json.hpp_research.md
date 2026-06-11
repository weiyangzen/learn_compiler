# Research: sources/babeltrace/src/cpp-common/bt2c/parse-json.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/parse-json.hpp`
- Purpose: header-only streaming JSON parser that emits listener callbacks instead of building a tree directly.
- Important symbols: `internal::JsonParser<ListenerT>`, `_expectVal()`, `_tryParseNull/Bool/Number/Str/Array/Obj`, duplicate-key stack `_mKeys`, public templated `parseJson(...)`.
- Dependencies/integration: built on `StrScanner`, `Logger`, `TextLoc`, and `bt2c::Error`; this is the lower-level parsing primitive used by `parse-json-as-val.cpp`.
- Risks/study notes: `_tryParseObjKey()` rejects valid empty-string keys because it checks `!str.empty()` rather than `str.data()`; duplicate JSON object keys are treated as fatal parse errors; number parsing prefers int paths first, then backtracks for real numbers to avoid regex cost on common integers.
