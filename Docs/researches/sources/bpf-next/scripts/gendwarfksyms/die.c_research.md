# Research: sources/bpf-next/scripts/gendwarfksyms/die.c

Source group: `group-004187-c948c2d8fed4`
Grouped report: `Docs/researches/groups/group-004187-c948c2d8fed4_research.md`

## `sources/bpf-next/scripts/gendwarfksyms/die.c`
- Purpose: global DIE cache for `gendwarfksyms`, keyed by `(die address, die_state)`, plus fragment storage for rendered type pieces.
- Important symbols: `die_map_get()`, `__die_map_get()`, `die_map_free()`, `die_map_add_string()`, `die_map_add_linebreak()`, `die_map_add_die()`. `DIE_HASH_BITS` defines hash-table size; `map_hits`/`map_misses` collect cache stats.
- Dependencies/integration: stores rendered DIE content as a list of `struct die_fragment` entries (`STRING`, `LINEBREAK`, `DIE`) which later drive type expansion in `types.c`.
- Risks/study notes: global mutable cache means lifecycle matters; `die_map_free()` is the real reset point. Empty FQN strings are treated specially to avoid freeing string literals. Cache identity is address-based, so it assumes stable libdw DIE addresses within a run.
