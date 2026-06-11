# Research: sources/binutils-gdb/gdb/guile/scm-symbol.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-symbol.c`
- Purpose: exposes GDB `symbol` objects to Scheme, supports symbol lookup/value extraction, and keeps symbol smobs `eq?`-stable while their backing objfile or architecture lives.
- Important symbols: `symbol_smob` wraps `struct symbol*`; objfile-owned symbols are tracked via `syscm_objfile_data_key`, arch-owned symbols via `syscm_gdbarch_data_key`; `lookup-symbol`, `lookup-global-symbol`, and `symbol-value` are the main operational APIs.
- Dependencies/integration: relies on block/frame/symtab/value bridges, `lookup_symbol`/`lookup_global_symbol`, and `read_var_value`. It also exports Python-compatible integer constants for location classes and search domains.
- Risks: invalidation on objfile deletion is explicit, so any later access must pass through `syscm_get_valid_symbol_smob_arg_unsafe`; `symbol-value` documents a real limitation: it cannot recover the original block used for lookup, so nested-function cases can produce incorrect values.
- Study notes: `lookup-symbol` defaults to the selected frame’s block when `#:block` is omitted; typedef symbols are rejected by `symbol-value`; `symbol-variable?` is based on `loc_class` filtering, not a richer semantic classification.
