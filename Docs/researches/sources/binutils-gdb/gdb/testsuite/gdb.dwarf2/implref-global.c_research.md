# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/implref-global.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/implref-global.c`
Companion fixture for synthetic references to globals, exporting `int global_var = 42` and a labeled `main`. The global is the only meaningful symbol; the study point is that the real test likely rewrites or augments its DWARF to present this object as a C++ reference target.
