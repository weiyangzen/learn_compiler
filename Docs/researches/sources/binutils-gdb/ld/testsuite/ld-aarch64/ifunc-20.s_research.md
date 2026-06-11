# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-20.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-20.s`
Single-file IFUNC test with both data and call references. `ifunc_ptr` stores `ifunc`, and `bar` calls `ifunc`. Integration role is making sure the linker handles mixed relocation kinds to a global IFUNC in one TU. Risk/study: good compact reference for IFUNC basics.
