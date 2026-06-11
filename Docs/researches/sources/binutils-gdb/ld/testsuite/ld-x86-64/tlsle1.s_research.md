# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsle1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsle1.s`
Purpose: writes zero directly to `%fs:foo@TPOFF` for local TLS `foo`. Integration role is baseline local-exec TLS relocation test. Study note: direct segment-relative store is the simplest LE form.
