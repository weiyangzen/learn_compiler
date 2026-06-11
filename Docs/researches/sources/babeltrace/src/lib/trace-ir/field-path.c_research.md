# Research: sources/babeltrace/src/lib/trace-ir/field-path.c

Source group: `group-000025-1145b1d521a1`
Grouped report: `Docs/researches/groups/group-000025-1145b1d521a1_research.md`

## `sources/babeltrace/src/lib/trace-ir/field-path.c`
- Implements `bt_field_path`, the older path-based cross-reference object: creation, destruction, scope/item count queries, indexed item borrowing, item-type querying, and refcount helpers.
- Dependencies are object/common/assert infra plus GLib `GArray`; integration is with MIP 0 option/variant/dynamic-array selector/length references and with `resolve-field-path.c`.
- Public getters are intentionally read-only; mutation helpers live inline in the header and are used by recursive path construction logic.
- Risk/study note: only index-item data has a dedicated getter; other item kinds are exposed by type only, so callers need type dispatch discipline.
