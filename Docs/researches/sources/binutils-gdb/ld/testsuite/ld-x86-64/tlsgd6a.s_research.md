# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd6a.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd6a.s`
Purpose: TLSGD with `.word 0x6666` before `call __tls_get_addr`, undefined `foo`. Integration role is unresolved-symbol prefix variant. Study point: likely paired with 6b/6c for separate definition/call-form coverage.
