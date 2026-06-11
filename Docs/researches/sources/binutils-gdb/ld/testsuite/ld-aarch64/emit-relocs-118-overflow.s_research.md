# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-118-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-118-overflow.s`
Overflow case for 64-bit load with checked `#:tprel_lo12:v2`. Padding puts `v2` beyond the valid low-12 slot. Study note: this exercises the checked eight-byte access relocation flavor.
