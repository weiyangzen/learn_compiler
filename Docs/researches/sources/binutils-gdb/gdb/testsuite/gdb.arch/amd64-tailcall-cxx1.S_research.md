# Research: sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.S

Source group: `group-000369-ab58681683ce`
Grouped report: `Docs/researches/groups/group-000369-ab58681683ce_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.arch/amd64-tailcall-cxx1.S`
Pregenerated optimized C++ assembly/DWARF for one side of a cross-file tailcall test. It defines `_Z1gi` (`g(int)`) storing into volatile `v`, and `main` calling `_Z1fi`; DWARF includes a declaration DIE for `f` plus a `DW_TAG_GNU_call_site` describing the call argument `1`. Integration role is to let GDB reconstruct call-site/tailcall chains even if linkage-name data is sparse or split across translation units. Study note: the debug info, especially the abstract `f` declaration and call-site DIE, is the payload.
