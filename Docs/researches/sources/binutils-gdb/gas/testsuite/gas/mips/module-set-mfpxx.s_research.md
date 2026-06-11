# Research: sources/binutils-gdb/gas/testsuite/gas/mips/module-set-mfpxx.s

Source group: `group-000260-d22f7752e16f`
Grouped report: `Docs/researches/groups/group-000260-d22f7752e16f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/module-set-mfpxx.s`
Combines module directives with `.set push/.set pop` scoped overrides for `fp=32` and `fp=64`, then assembles `add.s` and `add.d`. Its role is to verify temporary `.set fp=*` changes override module defaults without permanently mutating surrounding state.
