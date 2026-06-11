# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-19a.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/ifunc-19a.s`
Data relocation fixture storing `.dc.a foo1` rather than `foo`. It pairs with `19b.s` to test direct references to an IFUNC alias symbol. Study note: subtle difference from `18a.s` is which symbol name is encoded in data.
