# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relasz.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relasz.s`
Function `func` loads `foo` through GOT then dereferences it. Integration role is likely testing relocation section sizing/counts involving GOT loads and an additional memory read. Study note: tiny but produces both text and data relocation consequences in final links.
