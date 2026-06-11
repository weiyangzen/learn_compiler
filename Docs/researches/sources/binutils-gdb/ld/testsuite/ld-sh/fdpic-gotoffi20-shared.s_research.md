# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotoffi20-shared.s`
Shared FDPIC data-symbol test for `@GOTOFF` using `movi20`. Function `f` materializes `foo@GOTOFF`, then does `mov.l @(r0,r12), r1`; data object `foo` lives in `.data`. This checks direct GOT-base-relative data access rather than GOT-entry indirection. Risk/study: the second load means the computed address points at the object, not a GOT slot.
