# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-break-on-asm-line.S

Source group: `group-000368-90098d1c79c1`
Grouped report: `Docs/researches/groups/group-000368-90098d1c79c1_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-break-on-asm-line.S`
Purpose: regression test that line breakpoints in assembler stop on the requested line even if the line looks like part of a function prologue. Important symbols: `main`, `test`, and the marked `push %rbp /* Break here.  */` followed by `mov %rsp, %rbp` and later `nop /* Incorrect.  */`. Dependencies: x86-64 assembler and line tables. Integration role: ensures GDB does not let prologue-skipping logic override an explicit source-line breakpoint. Risks/study notes: deliberately tiny; the behavior under test is entirely about source-to-PC mapping.
