# Research: sources/binutils-gdb/gas/testsuite/gas/mep/branch1.s

Source group: `group-000255-200c2acb9fba`
Grouped report: `Docs/researches/groups/group-000255-200c2acb9fba_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mep/branch1.s`
Minimal branch relocation test: `beq $4,$5,foo` branches to a later global label after padding `nop`s. It targets basic label resolution for MeP conditional branches. Study note: the surrounding `nop`s make the branch distance explicit and simple.
