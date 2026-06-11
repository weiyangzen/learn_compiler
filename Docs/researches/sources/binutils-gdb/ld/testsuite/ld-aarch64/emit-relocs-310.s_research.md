# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-310.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-310.s`
Low-15 GOTOFF load relocation fixture using `ldr [x1, #:gotoff_lo15:global*]`. It covers another GOT-offset addressing form. Study note: unlike the `movz/movk` GOTOFF files, this exercises direct memory operands.
