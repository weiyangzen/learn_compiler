# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-bar.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-bar.s`
Local-symbol addend fixture with string literal `.LC0`, data object `b`, and function `bar` addressing that literal via `adrp/add`. Integration role is checking relocation addends against local section symbols across both data and text. Study note: pairs with `emit-relocs-local-addend-foo.s`.
