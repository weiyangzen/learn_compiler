# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum835769.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/erratum835769.s`
Substantial AArch64 fixture for Cortex/A53 erratum 835769 handling. Functions `a1ldr`, `a5ldr`, `a6ldr`, and `a7str` create vulnerable instruction sequences involving post-indexed load/store and multiply/add patterns; `main` calls some of them. Integration role is linker workaround insertion/patching tests. Risks include intentionally odd duplicated symbol declarations and reliance on exact instruction adjacency.
