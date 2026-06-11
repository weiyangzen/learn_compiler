# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/mte-tagged-frame-bar.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/mte-tagged-frame-bar.s`
CFI/MTE frame metadata fixture using `.cfi_mte_tagged_frame` in function `bar`. Integration role is testing linker preservation/merging of MTE-tagged-frame unwind info. Risk/study: compare with `mte-tagged-frame-foo.s`, which lacks the tagged-frame marker.
