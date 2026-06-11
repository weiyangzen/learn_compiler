# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ops.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ops.c`
Expression-ops fixture exposing global `value`, pointer `ptr`, and inline-asm-created global labels `func_label` and `main_label`. The static `func()` and `main()` exist to place those labels into the object for symbol/address expression tests. Risk is assembler/linker dependence on the inline label syntax.
