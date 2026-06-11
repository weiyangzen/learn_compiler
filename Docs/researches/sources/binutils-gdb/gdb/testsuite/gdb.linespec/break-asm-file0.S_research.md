# Research: sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file0.S

Source group: `group-000388-c48be80ca2a9`
Grouped report: `Docs/researches/groups/group-000388-c48be80ca2a9_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.linespec/break-asm-file0.S`
Assembler fixture defining `func2` and `func` plus handcrafted DWARF v2 `.debug_info`, `.debug_abbrev`, and `.debug_line` for file `a/break-asm-file0.S`. Its role is precise line-table testing for asm source files, including a same-line entry to mark end-of-prologue; risks are high brittleness because line tables are hand-authored and architecture/toolchain syntax matters.
