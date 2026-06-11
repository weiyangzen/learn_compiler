# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-shared.s`
Shared FDPIC `@GOTOFFFUNCDESC` test using `movi20` instead of a literal pool. Function `f` materializes the GOT-relative offset and adds `r12`; local `foo` provides the descriptor target. This covers a separate immediate relocation encoding. Risk: immediate-width constraints matter here more than in literal-pool forms.
