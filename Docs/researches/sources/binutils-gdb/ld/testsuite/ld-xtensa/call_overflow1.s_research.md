# Research: sources/binutils-gdb/ld/testsuite/ld-xtensa/call_overflow1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-xtensa/call_overflow1.s`
Purpose: Xtensa `_start` issues `call8 a` then pads with many `nop.n` instructions to create long-distance call overflow conditions. Integration role is first chunk of a multi-object call-range regression. Study note: distance is the whole test.
