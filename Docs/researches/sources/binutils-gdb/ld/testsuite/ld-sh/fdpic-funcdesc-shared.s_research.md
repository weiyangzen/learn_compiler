# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-shared.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-shared.s`
Minimal SH FDPIC shared-object test for `@FUNCDESC` relocation emission in data. It defines object `bar` containing `.long foo@FUNCDESC`, then a trivial function `foo`; this checks that function descriptor references are representable as data in a shared build. Dependency is the SH FDPIC ABI and linker support for function descriptors. Risk/study: value semantics are descriptor addresses, not code addresses, which matters when comparing with plain symbol relocations.
