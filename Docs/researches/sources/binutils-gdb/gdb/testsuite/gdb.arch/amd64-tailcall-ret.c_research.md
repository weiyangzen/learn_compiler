# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.c

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-ret.c`
Source defining volatile `v`, noinline/noclone `g()` assigning `2`, `f()` calling `g()`, and `main()` calling `f()` twice then setting `v = 3`. The interesting effect is the optimizer’s conversion of `f` into a tail jump. No dependencies beyond compiler attributes. Study note: comments `/* first */` and `/* second */` likely anchor debugger expectations.
