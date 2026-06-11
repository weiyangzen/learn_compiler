# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-311.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-311.s`
GC test for `R_AARCH64_ADR_GOT_PAGE` using `adrp x3,:got:gempy`. It isolates a GOT-page relocation under section garbage collection. Study note: page-only references can be easy for GC logic to mishandle.
