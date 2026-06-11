# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-257.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-257.s`
GC-focused version of mixed absolute data relocations: `.xword tempy2` in text and `.word/.hword` references in `.data`. Integration role is checking section GC’s handling of relocation records in kept vs discarded sections. Study note: same relocation shapes as `emit-relocs-257.s`, different test intent.
