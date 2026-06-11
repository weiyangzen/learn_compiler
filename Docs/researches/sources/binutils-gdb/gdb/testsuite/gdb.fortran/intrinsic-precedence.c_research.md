# Research: sources/binutils-gdb/gdb/testsuite/gdb.fortran/intrinsic-precedence.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.fortran/intrinsic-precedence.c`
Single-function C stub defining `kind(int)` to return `7`. It exists to collide with the Fortran intrinsic name `kind`, giving mixed-language name-resolution tests a concrete C symbol; there are no real dependencies, and the important point is the deliberate semantic irrelevance of the implementation.
