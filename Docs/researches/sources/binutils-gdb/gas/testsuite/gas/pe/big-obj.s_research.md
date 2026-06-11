# Research: sources/binutils-gdb/gas/testsuite/gas/pe/big-obj.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pe/big-obj.s`
Purpose: stress test for PE bigobj support via enormous symbol/section count. Symbols/config: nested `.irp` loops generate many globals and `.data$...` sections. Integration role: exercises object-format limits, section naming, and symbol table scaling. Risks/study: macro expansion count is the whole test; readability is secondary.
