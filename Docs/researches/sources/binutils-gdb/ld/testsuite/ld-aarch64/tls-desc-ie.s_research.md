# Research: sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-desc-ie.s

Source group: `group-000498-5131708ad6af`
Grouped report: `Docs/researches/groups/group-000498-5131708ad6af_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-aarch64/tls-desc-ie.s`
Mixed TLS Desc and IE access test. `v2` is accessed with plain GD-like TLSDESC that should not relax; `v1` is accessed via TLSDESC and IE, and comments expect TLSDESC-GD to relax to IE. Integration role is TLS relaxation correctness. Risk/study: the file explicitly documents expected relaxation outcomes.
