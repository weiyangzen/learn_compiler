# Research: sources/binutils-gdb/ld/testsuite/ld-s390/tlspic_64.td

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/tlspic_64.td`
Purpose: s390x test descriptor for `tlspic1.s` + `tlspic2.s`, linked as shared and checked via `.tdata` dump regexes. Integration role: expected-data harness for the 64-bit PIC TLS suite. Risk: depends on stable emitted `.tdata` ordering.
