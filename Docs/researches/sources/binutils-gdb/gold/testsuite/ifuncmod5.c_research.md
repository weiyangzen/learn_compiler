# Research: sources/binutils-gdb/gold/testsuite/ifuncmod5.c

Source group: `group-000448-8e6707d07345`
Grouped report: `Docs/researches/groups/group-000448-8e6707d07345_research.md`

## `sources/binutils-gdb/gold/testsuite/ifuncmod5.c`
Purpose: reduced IFUNC provider without direct-call helper functions. It defines the same three IFUNC exports and visibilities as `ifuncmod1.c` but omits `get_foo_*`; integration is for function-pointer-only scenarios like `ifuncmain5.c`. Study note: this isolates relocations caused by address-taking from those caused by direct calls.
