# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-299.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-299.s`
128-bit vector-load low-12 relocation fixture with `ldr qN, [x3, #:lo12:tempy*]`. It covers the Q-register load/store relocation class. Study note: same pattern as byte/half/word/xword files, but for SIMD width.
