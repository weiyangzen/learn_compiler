# Research: sources/binutils-gdb/ld/testsuite/ld-s390/reloctlsle-1.s

Source group: `group-000504-4e9f4b46e7ad`
Grouped report: `Docs/researches/groups/group-000504-4e9f4b46e7ad_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-s390/reloctlsle-1.s`
Purpose: tests local-exec TLS relocations on s390 with `foo@NTPOFF` stored in `.data` and referenced from `bar`. Important config: `.tbss,"awT"`, aligned `foo`, and two NTPOFF expressions (`foo@NTPOFF`, `foo@NTPOFF+8`). Integration role: validates static TLS offset computation and addend handling. Risk: depends on exact TLS model semantics.
