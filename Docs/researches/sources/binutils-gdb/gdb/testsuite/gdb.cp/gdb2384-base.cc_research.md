# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2384-base.cc

Source group: `group-000378-2e64f241382d`
Grouped report: `Docs/researches/groups/group-000378-2e64f241382d_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/gdb2384-base.cc`
Purpose: implementation CU for base/derived method-resolution regression. Symbols/deps: includes `gdb2384-base.h`, defines `base::base`, `base::meth`, and `derived::derived`, with `using namespace B;`. Role/risks/notes: namespace `B::x` coexists with member `base::x`, which is likely the lookup edge being exercised.
