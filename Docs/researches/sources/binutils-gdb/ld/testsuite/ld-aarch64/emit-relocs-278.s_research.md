# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-278.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-278.s`
Byte-load low-12 relocation emitter using `ldr bN, [x3, #:lo12:tempy*]`. It exercises low-12 load/store relocation classes for byte accesses. Study note: width-specific relocation encodings are the whole point.
