# Research: sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff1.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/tlstpoff1.s`
SH executable test focused on `@GOTTPOFF` initial-exec access to TLS symbol `x`. Function `foo` builds `r12` from `_GLOBAL_OFFSET_TABLE_`, loads `x@GOTTPOFF`, adds `gbr`, then dereferences the TLS object. Dependencies are companion TLS definition and SH TLS IE ABI. Risk/study: the return path restores only `r12`, so this is a minimal callable probe rather than a full program.
