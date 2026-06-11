# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/var-access.c

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/var-access.c`
Minimal C driver with a global `buf[8]` and a `main_label` inline asm symbol for debugger anchoring. Its role is to provide known-address storage and a stable stop point for DWARF variable-access tests; there are no external dependencies beyond the compiler, and the only real risk is accidental optimization or layout changes if the file stops being this minimal.
