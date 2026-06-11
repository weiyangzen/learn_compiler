# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-const.S

Source group: `group-000383-27ab5e08245c`
Grouped report: `Docs/researches/groups/group-000383-27ab5e08245c_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-const.S`
This file builds a DWARF v2 CU that exercises `DW_TAG_constant`, `DW_TAG_const_type`, and a variable whose location is a manually encoded `DW_OP_consts` plus `DW_OP_stack_value`. Important symbols are `twelve`, `val8`, `Ltype_const`, `Ltype_const8`, `Ltype_int`, and `Ltype_int8`; the hand-written SLEB128 for `-4294967296` is the key configuration detail. It integrates as a regression for constant-value and wide signed literal decoding. The fragile part is the manual expression encoding and comments noting assembler/GDB mismatches, which are the main study target.
