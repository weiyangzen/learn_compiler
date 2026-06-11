# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-basic.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-basic.S`
Purpose: canonical minimal DWARF-2 skeleton used by many other tests as a reference shape. It contains one function plus a CU, a subprogram DIE, one base type DIE, and a line table.
Important symbols/configuration: `func_cu1`, `.debug_info`, `.debug_abbrev`, `.debug_line`, simple `DW_AT_frame_base = DW_OP_reg5`. Dependencies/integration: baseline parser/symbol-table tests can use this when no malformed edge case is needed. Risks/study notes: because it is minimal and hand-written, it is a good comparison point for more exotic DWARF fixtures nearby.
