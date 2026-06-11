# Research: sources/babeltrace/src/ctf-writer/values.c

Source group: `group-000022-7a6b2b5baa8b`
Grouped report: `Docs/researches/groups/group-000022-7a6b2b5baa8b_research.md`

## `sources/babeltrace/src/ctf-writer/values.c`
- Purpose: implements the writer’s internal value system: typed scalar/container values, singleton null, copy/compare/freeze logic, and mutable private-value builders.
- Important symbols: concrete structs for bool/int/real/string/array/map, singleton `bt_ctf_value_null`/`bt_ctf_private_value_null`, create/set/get APIs, `bt_ctf_value_copy()`, `bt_ctf_value_compare()`, `_bt_ctf_value_freeze()`, map extension `bt_ctf_value_map_extend()`.
- Dependencies: GLib `GString`, `GPtrArray`, `GHashTable`, common object lifetime helpers, assertion macros.
- Integration role: backs environment attributes and other structured configuration objects in the writer; private-value APIs allow mutation before freezing while public `bt_ctf_value` views expose read-only access.
- Risks: many mutators rely on precondition macros to enforce hot/non-frozen state; container insert/replace paths manage refs manually and are easy to misuse if mirrored elsewhere; map keys are stored as `GQuark`s, so equality is string-based but storage is interned.
- Study notes: the split between `struct bt_ctf_value` and `struct bt_ctf_private_value` is API-facing only; internally they are the same pointer type with mutability gated by API and freeze checks.
