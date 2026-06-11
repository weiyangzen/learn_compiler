# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3-ivt.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/non-contiguous-mem/non-contiguous-mem-3-ivt.s`
Interrupt-vector-table companion for non-contiguous memory tests. Defines `vector_table2`, `irqhandler2`, and a branch to `foo`. Integration role is separate vector-section placement and reachability under region scripts. Risk/study: `.vectors` alignment to 2 KB is deliberate.
