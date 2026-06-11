# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-262.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-262.s`
Similar GOT-relative data relocation fixture, but both `.hword` entries use unmodified `_GOT_ - .`. It is a non-overflow/control variant of `260.s`. Integration role is ensuring smaller-width GOT-relative relocations still emit correctly when in range.
