# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-114-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-114-overflow.s`
Overflow case for signed-halfword TLS low-12 relocation using `ldrsh ... #:tprel_lo12:v2`. Layout pushes `v2` past the valid checked offset. Study note: same pattern as `112`, different access width/reloc flavor.
