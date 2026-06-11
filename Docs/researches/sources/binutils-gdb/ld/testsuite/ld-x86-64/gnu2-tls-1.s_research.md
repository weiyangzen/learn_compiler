# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gnu2-tls-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gnu2-tls-1.s`
Purpose: exercises TLSDESC/TLSCALL sequence in `main` for symbol `foo`, then dereferences `%fs:(%rax)`. Depends on TLS relocations and runtime TLS descriptor resolution. Integration role is checking linker handling of GNU2 TLS descriptor relocations on x86-64; study point is that `foo` itself is not defined here, so relocation semantics are the point.
