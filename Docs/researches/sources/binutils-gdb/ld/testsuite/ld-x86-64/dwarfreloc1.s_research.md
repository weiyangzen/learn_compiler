# Research: sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarfreloc1.s

Source group: `group-000507-f31977489f39`
Grouped report: `Docs/researches/groups/group-000507-f31977489f39_research.md`

## `sources/binutils-gdb/ld/testsuite/ld-x86-64/dwarfreloc1.s`
Purpose: minimal DWARF2 producer-side test defining variable DIE `i1` and local base-type DIE `.dwarfreloc1.0.2` inside the same CU. It depends on `.debug_info`, `.debug_abbrev`, `.debug_str`, and a real symbol `i1`; integration role is checking that `DW_FORM_ref4` and `DW_OP_addr` relocations are emitted and linked correctly. Risk/study note: the named DIE symbol `.dwarfreloc1.0.2` is meant to be referenced from another object, so the assembler/linker must preserve that debug symbol.
