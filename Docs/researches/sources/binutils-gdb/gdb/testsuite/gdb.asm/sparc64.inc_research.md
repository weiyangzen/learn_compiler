# Research: sources/binutils-gdb/gdb/testsuite/gdb.asm/sparc64.inc

Source group: `group-000371-2eec55173e72`
Grouped report: `Docs/researches/groups/group-000371-2eec55173e72_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.asm/sparc64.inc`
Purpose: SPARC64 backend using a 64-bit `save` frame and `return %i7 + 8`. The main debugger-facing detail is the 64-bit return path and faulting `ldx`-based exit.
