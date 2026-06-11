# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.cc

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.cc`
C++ source defining volatile global `v`, noinline/noclone `g(int)` that stores `x`, and `main` that calls external `f(1)`. Dependencies are just C++ ABI name mangling and attributes. Integration role is half of a split tailcall scenario where `f` is defined elsewhere. Study point: `main` has no explicit return, matching old-style minimal test code.
