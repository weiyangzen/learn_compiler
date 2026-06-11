# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-virtual.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-virtual.cc`
Virtual dispatch fixture with abstract base `A`, virtual inheritance through `B` and `C`, and diamond-derived `D`. `main` computes using direct calls and `A *ap = &d; ap->doit()/doit2()` at the breakpoint, which tests compiled-expression handling of virtual calls and virtual-base layout. Risk is ABI-specific vtable and vbptr layout, which is the whole target.
