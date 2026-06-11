# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-shared.s`
Shared FDPIC test for `@GOTOFFFUNCDESC`, producing an offset from the GOT base rather than a GOT entry load. Function `f` loads the relocation from `.L1` into `r1` and adds `r12`, yielding the descriptor address for `foo`. Dependency is linker computation of GOT-relative function descriptor offsets. Risk/study: this path should not dereference the GOT, unlike `@GOTFUNCDESC`.
