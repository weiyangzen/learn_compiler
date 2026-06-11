# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-unwind-long-insn.c`
Purpose: C driver that calls the assembly `bar` and `func` entry points. Integration role is to create a normal executable around the assembly prologue test; study note is that behavior is intentionally simple so any failure should point at unwind/prologue decoding.
