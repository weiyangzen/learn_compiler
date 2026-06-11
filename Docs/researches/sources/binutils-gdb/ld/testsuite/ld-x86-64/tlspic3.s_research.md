# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlspic3.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlspic3.s`
Purpose: same broad PIC TLS corpus as `tlspic1.s` but all `__tls_get_addr` calls are GOTPCREL-indirect and large-model base uses `%r15`. Integration role is alternate call-form stress test for TLS relaxations. Risk/study note: canonical sequence recognition must work across both PLT and GOT-indirect calls.
