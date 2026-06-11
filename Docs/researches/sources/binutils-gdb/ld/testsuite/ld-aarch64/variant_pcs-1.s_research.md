# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/variant_pcs-1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/variant_pcs-1.s`
AArch64 Variant PCS metadata test. It marks several symbols with `.variant_pcs`, mixes global/default/hidden/local and IFUNC/base variants, then issues calls between all combinations. Integration role is checking propagation and diagnostics around variant PCS mismatches and symbol typing. Study note: symbol taxonomy is the core content.
