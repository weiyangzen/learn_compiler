# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file1.S

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file1.S`
Second assembler fixture defining `func3` and a local `func`, with full subprogram DIEs and line tables for file `b/break-asm-file0.S`. It complements `break-asm-file0.S` to test multi-file asm source resolution and explicit function DIE handling; again, the main study area is the custom DWARF, not the nop-based code.
