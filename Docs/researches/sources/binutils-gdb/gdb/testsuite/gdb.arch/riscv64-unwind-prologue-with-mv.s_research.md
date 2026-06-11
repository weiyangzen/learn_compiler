# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.s

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.s`
Purpose: assembly testcase verifying unwinder understanding of `c.mv` in the prologue. Important symbols are leaf `bar` and `foo`, where `foo` copies `ra` into `t3`, saves `t3`, restores it, and moves back to `ra`; risk is that unwind logic may miss the nonstandard temporary register route for the return address.
