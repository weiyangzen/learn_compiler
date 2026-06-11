# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1c.c

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/gotpcrel1c.c`
Purpose: defines wrapper `myexit(int)` calling `exit`. Dependency is libc `exit`; integration role is supplying a final GOTPCREL jump target. Risk is minimal; it exists mainly to keep exit under a named test symbol.
