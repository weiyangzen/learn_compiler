# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/imported-unit.c

Source group: `group-000387-364e37a456bf`
Grouped report: `Docs/researches/groups/group-000387-364e37a456bf_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/imported-unit.c`
Standalone source for an imported-unit C++-like test, with `doit` and `main` both labeled via inline asm. The comment explains the intended logical C++ program and why raw C is used: easier control over `doit` start/end addresses. Integration role is supplying stable code locations while the DWARF assembler fabricates imported-unit structure around them.
