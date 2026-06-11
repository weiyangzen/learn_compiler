# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-discard.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/relr-discard.s`
`DT_RELR` plus discarded-section test. It creates `.discard.*` sections with GOT and data references to various symbol kinds. Integration role is ensuring discarded relocations do not pollute RELR packing or dynamic relocation tables. Study note: covers both GOT and ordinary data references.
