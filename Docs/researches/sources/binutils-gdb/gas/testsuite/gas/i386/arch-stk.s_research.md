# Research: sources/binutils-gdb/gas/testsuite/gas/i386/arch-stk.s

Source group: `group-000228-89884b117da5`
Grouped report: `Docs/researches/groups/group-000228-89884b117da5_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/arch-stk.s`
Exercises `.arch push`/`.arch pop` stack behavior, mixed with `.code16`, `.code32`, and `.code16gcc`. It is explicitly about state stacking and restoration rather than the `cmov*` instructions themselves; the notable risk is arch-stack imbalance/edge-case handling.
