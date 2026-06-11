# Research: sources/binutils-gdb/ld/testsuite/ld-sparc/tlsnopic.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sparc/tlsnopic.s`
Non-PIC SPARC TLS symbol provider. It defines hidden `.tbss` symbols `sh1`..`sh4`. Purpose is to supply executable- or local-scope hidden TLS variables for other tests. Integration is only via symbol visibility and TLS section membership.
