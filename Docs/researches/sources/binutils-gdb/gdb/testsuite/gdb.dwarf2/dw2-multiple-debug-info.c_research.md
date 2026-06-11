# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-multiple-debug-info.c

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-multiple-debug-info.c`
This C++ source defines namespace `sp1`, class `A` with many const data members and one normal `int i`, plus global object `a`. It integrates as material for a test involving multiple `.debug_info` sections or fragmented class metadata, though only the source-side object model is visible here. Important symbols are `sp1::A` and the series `c1`..`c10`, which make the class nontrivial in debug size/content. Study note: the class is intentionally simple semantically but rich enough to produce many DIEs.
