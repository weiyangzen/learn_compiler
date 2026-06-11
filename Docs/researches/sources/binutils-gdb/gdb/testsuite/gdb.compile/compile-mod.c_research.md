# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-mod.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-mod.c`
C analogue of the C++ user-expression helper: `#pragma GCC user_expression` marks `_gdb_expr()` as debugger-generated code that mutates `globalvar`. Integration role is injected-expression compilation in plain C mode. Risk is again pragma/toolchain support.
