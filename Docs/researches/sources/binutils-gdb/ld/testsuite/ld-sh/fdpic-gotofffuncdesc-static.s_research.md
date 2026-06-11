# Research: sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-static.s

Source group: `group-000506-bcb396de227a`
Grouped report: `Docs/researches/groups/group-000506-bcb396de227a_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-sh/fdpic-gotofffuncdesc-static.s`
Static-mode version of the previous `@GOTOFFFUNCDESC` pattern. `_start` computes the descriptor address by adding `r12` to the relocated offset. Integration is checking GOT-offset relocation resolution in final executables. Study note: identical code shape to shared mode makes it easy to compare relocation records only.
