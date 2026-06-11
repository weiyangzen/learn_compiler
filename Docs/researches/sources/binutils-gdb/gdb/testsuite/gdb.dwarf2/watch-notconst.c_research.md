# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/watch-notconst.c`
Driver side of a two-file watchpoint test: `g` does a simple computation, `main` calls externally defined `f`. The integration role is linking with `watch-notconst2.S` so GDB can test watching optimized locals across calls; the main dependency is that `f` comes from the assembly fixture, not this C file.
