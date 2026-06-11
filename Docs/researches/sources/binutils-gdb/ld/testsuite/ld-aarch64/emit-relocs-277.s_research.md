# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-277.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-277.s`
Low-12 add relocation fixture using `add xN, x3, #:lo12:tempy*`. It complements `adrp` inputs to form full page+offset sequences. Risk/study: linker must keep addend/section semantics consistent with the page-high relocation.
