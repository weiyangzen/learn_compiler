# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-4.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-branch-4.s`
Purpose: tests indirect 16-bit call/jump forms and `retw` in both syntaxes. Important items are `callw`/`jmpw` against `%ax` and memory, plus Intel `WORD PTR` equivalents. Integration role is validating operand-size-sensitive branch parsing in 64-bit mode; risk/study note: this is a good study file for how GAS distinguishes default `jmp` from explicit `jmpw`.
