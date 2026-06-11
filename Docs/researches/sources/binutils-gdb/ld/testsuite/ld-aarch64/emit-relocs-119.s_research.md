# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-119.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-119.s`
Unchecked 64-bit TLS low-12 relocation via `#:tprel_lo12_nc` with oversized `v2` and normal `v3`. It tests `_nc` semantics for the 64-bit load class. Study note: comments explicitly state no overflow should be issued for `v3`.
