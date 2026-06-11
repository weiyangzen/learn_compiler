# Research: sources/elfutils/libdw/dwarf_end.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_end.c`
- Purpose: full teardown for a `Dwarf *`, including package indices, CFI caches, CU trees, fake CUs, split/alt/DWP contexts, locks, and memory arenas.
- Important symbols: `dwarf_package_index_free`, `noop_free`, `cu_free`, `dwarf_end`.
- Dependencies: search-tree finalizers, CFI teardown, libelf `elf_end`, mutex/rwlock destruction, recursive `dwarf_end` for alt/split contexts.
- Integration role: central lifecycle cleanup for all resources allocated by `dwarf_begin[_elf]` and later lazy parsing.
- Risks: complex ownership graph; fake CUs and split DWARF share some resources (`fake_addr_cu`); recursive cleanup must avoid double-free, and visible code uses sentinel `(void *)-1` conventions.
- Study notes: `cu_free` is where per-CU abbreviation hashes and split-unit linkage are dismantled.
