# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/baseenum.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/baseenum.cc`
Enum-in-base lookup fixture with two namespaces: one where `C` inherits `A` twice via `B1`/`B2`, and another namespaced variant where only one base path carries enum `E`. Breakpoints in `C::test` and `N::C::test` exercise whether unqualified `X` resolves correctly through inherited enums. Risk is ambiguity rules differing between inheritance patterns.
