# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd10.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/tlsgd10.s`
Purpose: large-model GD sequence using computed GOT base and `__tls_get_addr@pltoff`, with `%r15` preserved on stack. Integration role is large-code-model TLSGD coverage. Risk/study note: no TLS definition here, so symbol is external.
