# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-entry-value.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-entry-value.S`
This file injects DWARF v3 for function `f` and parameter `param`, with a `.debug_loc` entry using `DW_OP_GNU_entry_value` wrapping `DW_OP_reg0`. It depends on `f_start`/`f_end` from the companion C file and integrates as a direct regression for GDB’s entry-value evaluation. Important symbols are `debug_start`, `loclist`, `type`, and the abbrev entries for subprogram/formal parameter. The main risk is GNU-extension opcode handling and the fact that location uses a section offset rather than inline exprloc.
