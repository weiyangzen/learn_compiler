# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesci20-static.s`
Static analogue of the `movi20 #foo@GOTOFFFUNCDESC` test. `_start` computes the descriptor address directly from `r12` plus relocated immediate. Integration role is static-link validation of SH FDPIC GOT-offset function-descriptor relocations. Study note: another good pair for shared-vs-static relocation diffing.
