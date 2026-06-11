# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-inherit.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-inherit.cc`
Multiple-inheritance compile fixture: `D` derives from `A`, `B`, and `C`, each defining `do_it`. `main` explicitly calls `d.A::do_it`, `d.B::do_it`, and `d.C::do_it` at the breakpoint, exercising base qualification and subobject selection. Risk is ABI-dependent base layout, which is exactly why it matters for compiled expressions.
