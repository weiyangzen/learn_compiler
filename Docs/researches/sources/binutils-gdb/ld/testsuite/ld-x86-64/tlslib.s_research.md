# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlslib.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlslib.s`
Purpose: defines shared-library TLS globals `sG1..sG8` and dummy `__tls_get_addr` returning `%rdi`. Integration role is provider object for many TLS relaxation/link tests. Study note: dummy resolver exists only to satisfy linkage and make relocations inspectable, not to implement real TLS.
