# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesc-shared.s`
Shared FDPIC test for loading a function descriptor through the GOT using PC-relative literal loading. Function `f` loads `.L1` into `r0`, indexes via `r12` (GOT base), and dereferences `foo@GOTFUNCDESC` into `r1`. Dependencies are SH FDPIC conventions and linker synthesis of GOT function-descriptor entries. Risk: this assumes the ABI meaning of `r12` as the GOT anchor.
