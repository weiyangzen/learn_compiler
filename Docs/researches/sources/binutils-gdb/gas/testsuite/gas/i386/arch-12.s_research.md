# Research: sources/binutils-gdb/gas/testsuite/gas/i386/arch-12.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-12.s`
Uses `.arch .3dnowa` then emits `pswapd` and `pminub`. The key question here is what features `.3dnowa` implies transitively; risk is incorrect implication tables.
