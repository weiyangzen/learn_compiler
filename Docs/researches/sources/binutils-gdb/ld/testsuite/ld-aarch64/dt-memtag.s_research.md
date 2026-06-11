# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/dt-memtag.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/dt-memtag.s`
Tiny AArch64 input for testing `DT_AARCH64_MEMTAG_MODE`. Symbol `foo` self-references with `.xword foo`, creating a dynamic relocation candidate in text. Integration role is loader-note/dynamic-tag coverage rather than functional code. Risk/study: extremely small, so most behavior comes from linker options/scripts.
