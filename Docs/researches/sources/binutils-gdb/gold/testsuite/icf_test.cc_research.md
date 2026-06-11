# Research: sources/binutils-gdb/gold/testsuite/icf_test.cc

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/icf_test.cc`
Purpose: canonical positive ICF test. `kept_func(int)` and `folded_func(int)` are recursively self-similar and both call `common()`, so they should fold; integration is to exercise linker equivalence of recursive call graphs. Study note: recursion means the linker must reason past self-references, not just flat byte identity.
