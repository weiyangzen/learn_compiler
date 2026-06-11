# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-ld-lw-foo.s

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-ld-lw-foo.s`
Purpose: RV64 prologue-scanning testcase modeling stack-canary loads before `ra` is saved. Key instructions are `lla`, `lw`, `ld`, `c.lw`, `c.ld`, then `sd ra,16(sp)` and `sd s0,8(sp)`; integration role is reproducing a glibc-like prologue pattern that can break naive unwinders.
