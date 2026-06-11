# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-115.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-115.s`
`ldrsh` `_nc` low-12 TLS relocation test with oversized `v2` and safe `v3`. It verifies that unchecked relocation forms do not diagnose the large offset. Study note: same semantic pair as `113`, but for halfword load/store classes.
