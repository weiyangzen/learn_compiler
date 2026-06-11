# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-relative-dwo.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/fission-relative-dwo.c`
Minimal program for relative `.dwo` path handling: it defines `global_var[100]` and a `main` carrying `main_label`. There are no code dependencies beyond the toolchain; integration role is to provide a real object/symbol table for tests that manipulate DWO path resolution, with the global array serving as a nontrivial object symbol.
