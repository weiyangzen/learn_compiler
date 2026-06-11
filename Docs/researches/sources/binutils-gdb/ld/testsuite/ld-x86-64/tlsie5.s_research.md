# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsie5.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsie5.s`
Purpose: intentionally odd `xorq %rax, foo@GOTTPOFF(%rip), %rax` followed by dereference, with local TLS `foo`. Integration role is negative/edge-case IE relocation handling. Risk/study note: unusual syntax suggests assembler/linker rejection or special parsing path under test.
