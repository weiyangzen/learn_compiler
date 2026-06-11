# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-mv.c`
Purpose: harness for an RV64 testcase where the prologue uses `c.mv`. Integration is `main -> foo`, with `bar` supplied by assembly; the C side is intentionally inert so failures isolate compressed-move prologue handling.
