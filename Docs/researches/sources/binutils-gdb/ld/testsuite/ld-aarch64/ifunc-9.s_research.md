# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-9.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-9.s`
IFUNC data-anchor test. Startup code addresses `.LANCHOR0`, and `.data` stores `.xword foo` where `foo` is an IFUNC. Integration role is testing how IFUNC relocations behave inside ordinary data anchors. Risk/study: local data anchor naming can affect relaxation but not intended semantics.
