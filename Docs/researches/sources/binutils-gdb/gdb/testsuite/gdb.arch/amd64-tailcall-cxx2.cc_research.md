# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.cc

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx2.cc`
Simple noinline/noclone C++ definition of `f(int)` that calls external `g(x + 1)`. Its sole purpose is to induce optimized sibling-call codegen in the paired assembly. No other dependencies. Study note: the source is straightforward; the paired DWARF tailcall metadata is what matters.
