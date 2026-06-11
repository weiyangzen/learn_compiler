# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-bp-infcall.c

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv-bp-infcall.c`
Purpose: simple inferior-call/breakpoint target on RISC-V. `dummy_call` contains an empty asm with `"memory"` clobber to prevent optimization away, and `main` calls it. Integration role is a stable call site for breakpoint interactions during inferior function calls.
