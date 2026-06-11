# Research: sources/binutils-gdb/ld/testsuite/ld-scripts/empty-address-2.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-scripts/empty-address-2.s`
Purpose: emits `__data_end` and then aligns `.text` with `.p2align 4`. Integration role: likely checks whether an empty output section’s end symbol is stable across following alignment. Risk: the alignment side effect is the point.
