# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-foo.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/emit-relocs-local-addend-foo.s`
Companion local-addend fixture defining literal `.LC0`, object `a`, and function `foo`. It is used with `...-bar.s` to test local addend handling and potential merge/dedup behavior. Risk/study: local section symbols drive the interesting relocation cases.
