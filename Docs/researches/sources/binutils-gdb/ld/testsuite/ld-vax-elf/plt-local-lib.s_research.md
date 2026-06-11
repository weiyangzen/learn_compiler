# Research: sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-lib.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-vax-elf/plt-local-lib.s`
Library/provider side for VAX PLT locality tests. It defines functions `foo_extern`, `foo_local`, hidden `foo_hidden`, and `foo_rehidden`, each calling the same full set of symbols. Integration is comprehensive call-matrix coverage across visibility and locality classes inside a DSO. Study note: repeated bodies are intentional to observe how relocation type depends on caller/callee class.
