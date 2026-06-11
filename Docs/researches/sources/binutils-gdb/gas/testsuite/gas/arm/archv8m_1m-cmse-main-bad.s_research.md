# Research: sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main-bad.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arm/archv8m_1m-cmse-main-bad.s`
Purpose: negative Armv8.1-M CMSE-main/VFP register-list and system-register access tests. Important symbols/config: invalid `clrm`, `vscclrm`, `vldr/vstr` with bad system regs or immediates. Dependencies: parser/validator for new register-list and special-load/store forms. Integration role: ensures strict operand legality. Risks/study: comments classify each rejected pattern.
