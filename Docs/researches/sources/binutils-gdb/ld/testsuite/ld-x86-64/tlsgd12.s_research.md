# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd12.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd12.s`
Purpose: minimal `leaq foo@TLSGD(%rip), %rdi; call __tls_get_addr` without symbol definition. Integration role is undefined-symbol or relocation-only GD test. No runtime logic.
