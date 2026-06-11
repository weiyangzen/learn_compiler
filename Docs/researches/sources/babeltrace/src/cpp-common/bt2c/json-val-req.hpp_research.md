# Research: sources/babeltrace/src/cpp-common/bt2c/json-val-req.hpp

Source group: `group-000014-241e6684d823`
Grouped report: `Docs/researches/groups/group-000014-241e6684d823_research.md`

## `sources/babeltrace/src/cpp-common/bt2c/json-val-req.hpp`
- Purpose: adapts the generic `ValReq` requirement/validation framework to the local JSON AST types.
- Important symbols: `internal::JsonValOps` plus aliases like `JsonValReq`, `JsonUIntValReq`, `JsonObjValReq`, `JsonStrValInSetReq`.
- Dependencies/integration: depends on `json-val.hpp`, `val-req.hpp`, and `TextLoc`; provides the type-erased operations the generic validator needs.
- Risks/study notes: `JsonValOps` hardcodes English articles/type names for diagnostics; any new `JsonValType` must be wired here or it aborts via `bt_common_abort()`.
