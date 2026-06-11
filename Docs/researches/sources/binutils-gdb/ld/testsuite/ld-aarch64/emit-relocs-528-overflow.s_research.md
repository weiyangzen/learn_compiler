# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-528-overflow.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-528-overflow.s`
Overflow case for `add x20, x9, #:dtprel_hi12:v2` with a 16 MiB TLS gap. It tests checked DTPREL high-12 add relocations. Study note: size choice is specifically tuned to exceed the encoded range.
