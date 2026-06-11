# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ifunc.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-ifunc.c`
GNU indirect-function fixture: `gnu_ifunc` is declared as `%gnu_indirect_function` via inline asm and resolves to `final`, while `gnu_ifunc_alias` is an alias used from `main`. This tests whether GDB’s compile machinery handles IFUNC symbols and aliases correctly. Risk is ELF/GNU toolchain specificity; it will not be portable outside supporting linkers/loaders.
