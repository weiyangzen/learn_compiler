# Research: sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-anonymous-func.S

Source group: `group-000382-18c02e8c66be`
Grouped report: `Docs/researches/groups/group-000382-18c02e8c66be_research.md`

## `sources/binutils-gdb/gdb/testsuite/gdb.dwarf2/dw2-anonymous-func.S`
Purpose: minimal DWARF test for anonymous subprogram DIEs, both nested and non-nested. Real code defines `func_cu1` and `func_cu2`; debug info omits `DW_AT_name` on two subprogram DIEs.
Important symbols/configuration: CU language set to Ada95, one named function DIE and two anonymous subprogram DIEs using the same code range for `func_cu2`. Dependencies/integration: exercises GDB’s ability to tolerate nameless functions during symbol table creation. Risks/study notes: repeated reuse of the same address range is deliberate and can expose duplicate/anonymous handling bugs.
