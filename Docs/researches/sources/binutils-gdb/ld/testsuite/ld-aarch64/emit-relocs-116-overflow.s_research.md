# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-116-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-116-overflow.s`
Overflow fixture for `ldrsw ... #:tprel_lo12:v2`. `v2` is forced just out of range. Integration role is checked low-12 TLS relocation error coverage for word-sign-extending loads. Risk/study: the boundary is relocation-width specific.
