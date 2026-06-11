# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-260.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-260.s`
Tests relocations against `_GOT_ - .` with `.word`, `.xword`, and `.hword`, including addends. It targets GOT-relative absolute-data relocation handling. Study note: the `.hword` with `+0x500` likely drives range/error behavior.
