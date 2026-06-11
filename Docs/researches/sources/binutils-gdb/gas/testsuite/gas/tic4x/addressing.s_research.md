# Research: sources/binutils-gdb/gas/testsuite/gas/tic4x/addressing.s

Source group: `group-000267-efac6646ab85`
Grouped report: `Docs/researches/groups/group-000267-efac6646ab85_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/tic4x/addressing.s`
Purpose: manual catalog of TI C3x/C4x addressing modes, register classes, conditions, and syntax variants. Important symbols/config: labeled sections by operand type (`Type_BI`, `Type_ind`, etc.), `.ifdef TEST_C4X`, extensive examples for indirect/direct/register/immediate/circular/bit-reversed addressing. Dependencies/integration: tightly coupled to the operand classes documented in `opclasses.h` and the TIC4X opcode tables. Risks/study notes: this is a high-value readable reference for how GAS maps TI dialect syntax to operand classes.
