# Research: sources/elfutils/tests/unit-info.c

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/unit-info.c`
Purpose: detailed validator for `dwarf_get_units` and `dwarf_cu_info`. Important symbols are the `struct info unit_info[MAX_UNITS]` cache, the first pass that records tags/version/unit type/id/address sizes, special handling for `DW_UT_skeleton` via `subdie.cu`, and the second pass that re-queries units with null info pointers to confirm stable metadata. Integration role is API-consistency coverage across many DWARF container styles; risks include a hard cap of 16384 units and tightly coupled assumptions about skeleton-unit behavior.
