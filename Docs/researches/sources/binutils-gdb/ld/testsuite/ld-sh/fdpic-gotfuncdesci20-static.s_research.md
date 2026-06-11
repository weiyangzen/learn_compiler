# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotfuncdesci20-static.s`
Static-mode version of the `movi20 #foo@GOTFUNCDESC` test. `_start` is the entry point, with local `foo` as the function symbol. Integration is the same relocation check under final static linkage. Study note: contrast with non-`i20` tests to see whether only relocation form changes while ABI flow stays identical.
