# Research: sources/binutils-gdb/sim/testsuite/cr16/testutils.inc

Source group: `group-000659-6171a4387557`
Grouped report: `Docs/researches/groups/group-000659-6171a4387557_research.md`

## `sources/binutils-gdb/sim/testsuite/cr16/testutils.inc`
CR16 assembly harness macros providing `_start`, `pass`/`fail`, syscall-based `exit`, register/value test helpers, and condition-bit utilities. It is the support layer for CR16 asm tests, with the main caveat that many macros assume specific scratch-register clobbers (`r0`–`r5`).
