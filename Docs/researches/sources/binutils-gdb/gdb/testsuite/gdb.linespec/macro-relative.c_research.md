# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/macro-relative.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/macro-relative.c`
Source for macro-relative include-path tests, deliberately including `../one/./header.h` so the textual include path matches another source’s line exactly. Runtime behavior is just `header_two_func(); return 0;`; the file’s real importance is source path spelling.
