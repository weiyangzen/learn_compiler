# Research: sources/elfutils/libdw/libdw_find_split_unit.c

Source group: `group-004711-3097eadec8ef`
Grouped report: `Docs/researches/groups/group-004711-3097eadec8ef_research.md`

## `sources/elfutils/libdw/libdw_find_split_unit.c`
Purpose: lazily resolve skeleton/split DWARF relationships via `.dwo` or `.dwp` files. Important symbols: `try_split_file`, `try_dwp_file`, `__libdw_find_split_unit`; it searches by `unit_id8`, links units with `__libdw_link_skel_split`, and caches failure/success in `cu->split`. Dependencies/integration: uses `dwarf_begin`, `dwarf_get_units`, package-index helpers, path construction, `split_tree`, and ELF fd handling. Risks/study notes: file discovery policy is heuristic and path-based; state sentinel `(Dwarf_CU *) -1` means “not searched yet,” later normalized to `NULL`.
