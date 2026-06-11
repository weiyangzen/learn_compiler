# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-funcdesc-static.s`
Static-executable analogue of the previous `@FUNCDESC` test. Key symbols are global object `bar`, function `foo`, and entry `_start`; the same relocation is exercised in non-shared mode. Integration role is verifying mode-dependent linker treatment of FDPIC function descriptors. Study note: having `_start` present makes this linkable as a final static image rather than only as a DSO fragment.
