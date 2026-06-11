# Research: sources/babeltrace/src/ctf-writer/field-path.c

Source group: `group-000020-7767fb5f6c87`
Grouped report: `Docs/researches/groups/group-000020-7767fb5f6c87_research.md`

## `sources/babeltrace/src/ctf-writer/field-path.c`
Purpose: implements a small refcounted path object describing how a field type refers to another field (used for sequence lengths and variant tags).

Important symbols/configuration:
- `bt_ctf_field_path_create()` initializes `root = BT_CTF_SCOPE_UNKNOWN` and an `indexes` `GArray<int>`.
- `bt_ctf_field_path_clear()`, `bt_ctf_field_path_copy()`, `get_root_scope()`, `get_index_count()`, `get_index()` provide basic path operations.
- `-1` index semantics are documented in the header, not here.

Dependencies/integration:
- Used by sequence and variant field types in [`field-types.c`](#sourcesbabeltracesrcctf-writerfield-typesc).
- Depends on GLib arrays and shared object lifetime.

Risks:
- `bt_ctf_field_path_clear()` assumes `field_path` and `indexes` are valid; there is no null guard.
- API is intentionally low-level; callers must maintain root scope and index semantics correctly.

Study notes:
- This object encodes structural navigation only, not actual field lookup execution.
- Copy is shallow in terms of primitive index values, which is exactly what this type needs.
