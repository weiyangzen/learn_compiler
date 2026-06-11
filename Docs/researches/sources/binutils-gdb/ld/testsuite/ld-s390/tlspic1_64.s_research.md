# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlspic1_64.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlspic1_64.s`
Purpose: 64-bit version of `tlspic1.s` with the same TLS-model matrix and symbol classes. Integration role: covers s390x relaxation and relocation handling, including `larl`-based `@indntpoff` access. Risk: again, code structure serves relocation coverage first; register dataflow is not the metric.
