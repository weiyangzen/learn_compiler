# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-309.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/gc-relocs-309.s`
GC test for `R_AARCH64_GOT_LD_PREL19` via `ldr x1, :got:sym309_notused`. Symbol `sym309_notused` is in common storage and likely should be discarded if unreferenced elsewhere. Integration role is ensuring GOT-related relocs are accounted for during GC.
