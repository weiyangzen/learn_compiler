# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-117.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-117.s`
Unchecked `ldrsw ... #:tprel_lo12_nc` TLS relocation example with large `v2` and follow-up `v3`. It ensures the linker still emits relocations without overflow diagnostics for `_nc`. Integration role is range-check policy coverage.
