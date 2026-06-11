# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-goti20-shared.s`
Shared FDPIC test for `@GOT` rather than function descriptors, again using `movi20`. Function `f` computes `foo@GOT` into `r0` and loads the GOT entry via `r12`. This targets ordinary symbol-address GOT relocations under SH FDPIC. Risk: unlike `@GOTFUNCDESC`, the GOT entry semantics are raw symbol address/value oriented, so confusing the two is a common study trap.
