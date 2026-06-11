# Research: sources/binutils-gdb/gdb/testsuite/gdb.ctf/dwarf2-and-ctf-2.c

Source group: `group-000379-4a1192247321`
Grouped report: `Docs/researches/groups/group-000379-4a1192247321_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.ctf/dwarf2-and-ctf-2.c`
Purpose: companion TU for mixed debug-format testing. It defines `var_ctf` and `foo()` returning it, likely to be built with CTF while the main TU uses DWARF. Integration role is verifying GDB can merge or consult both formats.
