# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a.s`
Mixed nomips16/mips16 PIC testcase: `foo` is regular PIC and self-calls via `%call16(foo)`; `bar` is MIPS16 and calls external `ext` after computing `_gp_disp`. Role is interworking plus local-data GOT use. Risk: MIPS16 GP bootstrap.
