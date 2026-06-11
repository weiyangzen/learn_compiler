# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-le-pic-1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tls-le-pic-1.s`
Purpose: function `func` computes address of TLS symbol `foo` with `%fs:0 + $foo@tpoff`, and defines `foo` locally in `.tbss`. Integration role is local-exec TLS in PIC/shared context. Study note: direct LE in PIC is valid only for local/static TLS cases.
