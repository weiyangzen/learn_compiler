# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-112.s`
Non-overflow counterpart for `ldrsb ... #:tprel_lo12:v2` with compact TLS layout. It validates normal relocation emission for the checked low-12 TLS access form. Dependency is assembler TLS relocation syntax. Study note: compare directly with the overflow variant to see the sole boundary condition.
