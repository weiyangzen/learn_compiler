# Research: sources/elfutils/libdw/dwarf_cu_dwp_section_info.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_cu_dwp_section_info.c`
- Purpose: parses DWARF package (`.dwp`) index sections, maps unit signatures/rows, works around >4GB offset truncation, and returns per-unit section offsets/sizes.
- Important symbols: `__libdw_read_package_index`, `__libdw_package_index`, `__libdw_dwp_unit_row`, `__libdw_dwp_section_info`, `__libdw_dwp_find_unit`, `__libdw_dwp_findcu_id`, public `dwarf_cu_dwp_section_info`.
- Dependencies: `libdwP.h`, raw section readers, `__libdw_next_unit`, CU lookup helpers.
- Integration role: core split-DWARF package support for locating debug info/abbrev/etc. per unit.
- Risks: complicated format/version handling (GNU v2 vs DWARF5); relies on practical unit ordering to repair truncated 32-bit offsets; if ordering assumptions fail it silently drops the repaired offset arrays.
- Study notes: section-number remapping normalizes DWARF4 GNU DebugFission and DWARF5 indices into one internal layout.
