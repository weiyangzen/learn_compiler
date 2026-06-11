# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst2.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst2.c`
Source counterpart to the assembly fixture, documenting the intended behavior of local `x` in `f`: initialized to `5`, call `g(2)`, then set to `i` and returned through `g(x)`. It is not compiled for the test, so its value is explanatory and line-number-defining; study note: the real artifact is the `.S`, and this file exists so the assembly’s DWARF still has a readable source narrative.
