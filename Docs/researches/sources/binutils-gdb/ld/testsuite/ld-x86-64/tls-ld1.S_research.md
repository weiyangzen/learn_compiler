# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-ld1.S

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-ld1.S`
Purpose: provides `get_ld/set_ld/test_ld` using `@tlsld` plus `@dtpoff`, storing local TLS object `ld` in `.tbss`. Integration role is runtime validation of LD TLS access patterns. Risk/study note: mixes PLT and GOTPCREL calls to `__tls_get_addr`.
