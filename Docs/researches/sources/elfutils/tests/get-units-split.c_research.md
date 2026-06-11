# Research: sources/elfutils/tests/get-units-split.c

Source group: `group-004723-918a61f438c1`
Grouped report: `Docs/researches/groups/group-004723-918a61f438c1_research.md`

## `sources/elfutils/tests/get-units-split.c`
Purpose: checks that `dwarf_get_units` exposes skeleton/split DWARF relationships. Important symbols: for `DW_UT_skeleton`, it treats `cudie.cu` as the skeleton CU and `subdie.cu` as the split CU, then compares IDs returned by `dwarf_cu_die(...,&id,...)`. Dependencies: `dwarf_get_units`, `dwarf_cu_die`, DWARF5 split-unit support. Integration role: regression test for DWO/split-CU discovery and ID pairing. Risks/study notes: only validates ID equality, not full structural linkage; returns immediately on missing/bad units; assumes test inputs contain at least one unit.
