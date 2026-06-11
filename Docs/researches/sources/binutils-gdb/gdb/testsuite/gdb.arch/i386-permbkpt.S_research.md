# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-permbkpt.S

Source group: `group-000370-e499b4997828`
Grouped report: `Docs/researches/groups/group-000370-e499b4997828_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/i386-permbkpt.S`
Purpose: minimal permanent-breakpoint target. `main` is just `int3; ret`, with `SYMBOL_PREFIX` support for naming. Integration role is straightforward: verify GDB breakpoint handling on a one-instruction function.
