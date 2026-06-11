# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-eliminate.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/copy-reloc-exe-eliminate.s`
Minimal copy-reloc elimination fixture: one `.data.rel.ro` pointer `p` to `global_a`. Integration role is likely checking that copy relocs can be optimized away or reduced under certain link modes. Study note: no code path, just relocation shape.
