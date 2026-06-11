# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-309.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-309.s`
Test for `R_AARCH64_GOT_LD_PREL19` range requirements. It defines `src` and uses `ldr x0, :got:src`, with comments documenting the valid `G(S)-P` interval. Integration role is GOT literal relocation emission/range testing.
