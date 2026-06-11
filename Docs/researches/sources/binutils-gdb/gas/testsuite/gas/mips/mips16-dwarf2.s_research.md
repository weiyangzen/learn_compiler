# Research: sources/binutils-gdb/gas/testsuite/gas/mips/mips16-dwarf2.s

Source group: `group-000259-e989800a9f86`
Grouped report: `Docs/researches/groups/group-000259-e989800a9f86_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/mips/mips16-dwarf2.s`
Purpose: MIPS16 DWARF2 test mixing `.loc`-annotated instructions, large alignment/padding, and hand-written `.debug_info`, `.debug_abbrev`, and `.debug_line` sections. Important symbols are `.Ltext0/.Letext0` and the manual debug labels; risk is address-size or line-table mismatches for compact MIPS16 code.
