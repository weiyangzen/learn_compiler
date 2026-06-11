# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc4.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsdesc4.s`
Purpose: canonical `leaq foo@tlsdesc(%rip), %rcx; call *foo@tlscall(%rcx)` with local TLS `foo`. Integration role is control case for file 3. Minimal.
