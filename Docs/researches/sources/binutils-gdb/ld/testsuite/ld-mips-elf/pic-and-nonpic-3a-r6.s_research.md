# Research: sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a-r6.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-mips-elf/pic-and-nonpic-3a-r6.s`
R6 PIC functions `foo` and `bar`: `foo` self-loads through `%call16(foo)` and loads `data`; `bar` calls external `ext`. Depends on companion starter and data relocation handling. Study `%call16/%got` sequencing with `jrc`.
