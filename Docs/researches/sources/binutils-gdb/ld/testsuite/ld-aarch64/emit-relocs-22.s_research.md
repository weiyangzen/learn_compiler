# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-22.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-22.s`
Simple PREL relocation fixture using `movz w13, :prel_g0:foo1` and `foo2`. It depends on linker emission of lower-16 PC-relative relocations. Integration role is raw relocation encoding coverage. Risk/study: symbols are undefined here by design.
