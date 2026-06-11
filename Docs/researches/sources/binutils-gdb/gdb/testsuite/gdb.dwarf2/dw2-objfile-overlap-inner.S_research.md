# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-objfile-overlap-inner.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-objfile-overlap-inner.S`
This assembly defines function `inner` and a CU whose `DW_AT_ranges` exactly covers that function while CU `low_pc` is zero. It integrates as one half of an overlapping-objfile/range scenario, likely paired with the outer object file. Important symbols are `_start`, `inner`, `.debug_ranges`, and line-table directory `/tmp` with file `inner.c`. Study note: the CU-level `low_pc = 0` plus nonempty ranges is the noteworthy configuration.
