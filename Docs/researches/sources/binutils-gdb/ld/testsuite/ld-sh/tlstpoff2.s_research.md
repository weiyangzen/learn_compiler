# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff2.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff2.s`
Companion file defining TLS `.tbss` symbols `x` and `y` plus function `bar` in custom section `barfn` performing the same `@GOTTPOFF` sequence. Integration role is testing multiple TLS definitions and section placement together. Risk/study: `bar` ends with `mov.l @r15+,r12` without a matching prologue save in the visible snippet, so runtime behavior is secondary to relocation generation.
