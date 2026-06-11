# Research: sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dprintf.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.mi/mi-dprintf.c`
Primary dprintf target with global `g`, function `foo` mutating it at two marked lines, and `main` printing to stdout/stderr after forcing unbuffered output via included `unbuffer_output.c`. It integrates as a realistic site for dprintf insertion and runtime formatted output, with `bar()` forcing `malloc`/`free` linkage so inferior function calls have required runtime support.
