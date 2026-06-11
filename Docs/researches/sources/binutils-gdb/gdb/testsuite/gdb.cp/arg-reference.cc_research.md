# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/arg-reference.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/arg-reference.cc`
Pass-by-value object fixture with class `Obj`, constructor/destructor, and `foo(Obj arg)` incrementing `arg.var`. `main` constructs `obj` and stops at `/* initialized */`, giving GDB a place to inspect copy semantics and argument representation. Risk is mostly about debug visibility of copy construction, not runtime logic.
