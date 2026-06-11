# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li.c

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/riscv64-unwind-prologue-with-c_li.c`
Purpose: C harness for the `foo` assembly routine and local `bar`. Integration is just `main -> foo -> bar`; study note is the comment references `-asm.s` while the visible assembly file is `-foo.s`, so filenames drift slightly even though the linkage intent is clear.
