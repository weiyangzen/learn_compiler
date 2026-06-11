# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-288.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-288.s`
Unchecked `movk xN, :prel_g0_nc:tempy*` relocation emitter. It covers the next instruction in a multi-slice PC-relative address materialization sequence. Study note: `_nc` again means no range checking.
