# Research: sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc3.s

Source group: `group-000503-a203966d1cc4`
Grouped report: `Docs/researches/groups/group-000503-a203966d1cc4_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-powerpc/notoc3.s`
Like `notoc.s` but `_start` additionally has `pld 3,_start`, making a pcrel load in a CFI-marked function. Role is notoc + pcrel interaction.
