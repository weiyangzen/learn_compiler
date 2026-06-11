# Research: sources/binutils-gdb/gas/testsuite/gas/pru/ldst.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/ldst.s`
Purpose: PRU load/store coverage for byte offsets, register offsets, and constant tables. Symbols/config: `lbbo/sbbo`, `lbco/sbco`, register slices, constant-table selectors `0/1/31`. Integration role: validates multiple addressing modes and operand-width/count rules. Risks/study: distinction between block offset (`bb*o`) and constant-table (`bc*o`) forms is central.
