# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-13a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-13a.s`
Data-reference half of a split IFUNC test. Function `foo` computes address of `xxx`, and `xxx` stores `.quad ifunc` defined elsewhere. Integration role is checking cross-file IFUNC data relocations. Study note: paired with `ifunc-13b.s`.
