# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-data.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-data.s`
Data-heavy `DT_RELR` fixture distinguishing local, hidden, global, absolute, weak-undef, and `_DYNAMIC` references in aligned vs unaligned sections. Integration role is verifying which relative relocations can be packed and which must stay explicit. Risk/study: comments note unaligned sections are currently not packed.
