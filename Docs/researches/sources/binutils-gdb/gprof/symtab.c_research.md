# Research: sources/binutils-gdb/gprof/symtab.c

Source group: `group-000453-e643c65a5217`
Grouped report: `Docs/researches/groups/group-000453-e643c65a5217_research.md`

## `sources/binutils-gdb/gprof/symtab.c`
Purpose: owns the main symbol table, initializes symbols, sorts/deduplicates entries, and provides address lookup.

Important symbols: `get_symtab_direct`, lazy `get_symtab`, `set_symtab`, `sym_init`, `symtab_finalize`, `sym_lookup`; `cmp_addr` orders by address, then prefers function symbols over non-functions and globals over statics.

Dependencies/integration: depends on `core_text_sect` size for trailing `end_addr`, and on `symtab_init` supplied by `gprof.c`. Every analysis stage uses its lookup/deduplication guarantees.

Risks/study notes: duplicate elimination encodes policy, not just normalization; it can change which symbol survives when aliases share an address. `sym_lookup` assumes sorted contiguous ranges and returns `0` for gaps between adjacent symbols.
