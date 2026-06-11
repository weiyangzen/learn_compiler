# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-shared.s`
Shared FDPIC GOT-function-descriptor test using `movi20` immediate form instead of a literal pool. Function `f` materializes `foo@GOTFUNCDESC` directly into `r0` and then dereferences through `r12`. This exercises a different relocation encoding path than the literal-pool variant. Risk/study: useful when validating linker relaxation or overflow handling for 20-bit SH immediates.
