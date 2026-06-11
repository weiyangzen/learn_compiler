# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt1.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-plt1.s`
Relocation-heavy text fragment `plt_relocs` using page-relative accesses to `var` plus `b bar` and `bl foo`. It is designed so GC must consider both data and code relocations. Study note: mixes PLT-like control transfers with ordinary address materialization.
