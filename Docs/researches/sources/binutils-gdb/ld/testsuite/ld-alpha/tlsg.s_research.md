# Research: sources/binutils-gdb/ld/testsuite/ld-alpha/tlsg.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-alpha/tlsg.s`
Alpha debug-section TLS relocation test. It defines TLS object `a` in `.tbss` and emits `.quad a !dtprel` in `.debug_foobar`. Integration role is handling TLS relocations in non-alloc debug data. Study note: tiny but ABI-specific.
