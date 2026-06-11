# Research: sources/binutils-gdb/gdb/testsuite/gdb.cp/ambiguous.cc

Source group: `group-000377-dfe641406970`
Grouped report: `Docs/researches/groups/group-000377-dfe641406970_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.cp/ambiguous.cc`
Large inheritance ambiguity fixture covering repeated base members, virtual inheritance, `[[no_unique_address]]` on supported GCC, and many objects initialized in `main`. The key purpose is debugger name lookup for ambiguous fields like `x`/`y` across `A1`, `A2`, `KV`, `LV`, `JVA1V`, etc. Risks are ABI/layout variance and compiler support for `[[no_unique_address]]`, both explicitly handled.
