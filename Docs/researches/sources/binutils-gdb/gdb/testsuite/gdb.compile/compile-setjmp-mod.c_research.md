# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp-mod.c

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-setjmp-mod.c`
Injected-expression helper using `#pragma GCC user_expression` and a local `jmp_buf` flow in `foo()`: `setjmp` returns 0, `longjmp` re-enters with 2, and then `done = 1`. `_gdb_expr()` just calls `foo()`, making this a compile/inject test for nonlocal jumps. Risks are significant: setjmp/longjmp across generated code can be sensitive to compiler/runtime conventions.
