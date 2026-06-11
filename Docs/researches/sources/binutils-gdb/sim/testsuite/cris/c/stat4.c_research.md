# Research: sources/binutils-gdb/sim/testsuite/cris/c/stat4.c

Source group: `group-000660-989a538ad35a`
Grouped report: `Docs/researches/groups/group-000660-989a538ad35a_research.md`

## `sources/binutils-gdb/sim/testsuite/cris/c/stat4.c`
Sysrooted `lstat` test on `"/" + argv[0]`; purpose is to confirm the executable is reachable as a regular file through absolute sysrooted lookup. Risk: relies on `argv[0]` shape.
