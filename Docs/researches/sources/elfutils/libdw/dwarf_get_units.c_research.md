# Research: sources/elfutils/libdw/dwarf_get_units.c

Source group: `group-004710-886141200b86`
Grouped report: `Docs/researches/groups/group-004710-886141200b86_research.md`

## `sources/elfutils/libdw/dwarf_get_units.c`
Implements unit iteration across `.debug_info` and, when present, legacy `.debug_types` via `dwarf_get_units`. Key outputs are `next_cu`, `version`, `unit_type`, `cudie`, and `subdie`; skeleton/type units get special handling through `SUBDIE` and `__libdw_find_split_unit`. It integrates as a higher-level iterator over already-indexed `Dwarf_CU` objects; risks are fake/nonstandard CU handles, section-boundary switching logic, and version/unit-type gating that zeroes returned DIEs.
