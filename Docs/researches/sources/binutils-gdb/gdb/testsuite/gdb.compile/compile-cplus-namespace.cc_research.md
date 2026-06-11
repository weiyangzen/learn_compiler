# Research: sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-namespace.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.compile/compile-cplus-namespace.cc`
Deep-namespace fixture with `N1::N2::N3::N4::S4`, static namespace and class data, and methods returning member/static state. `main` uses `using namespace` then touches `s4.s4int_` at the breakpoint, making namespace qualification and static-member lookup the core test surface. Risk is namespace debug naming differences.
