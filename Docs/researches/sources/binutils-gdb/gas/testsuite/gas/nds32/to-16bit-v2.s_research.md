# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/to-16bit-v2.s`
Purpose: more compression boundary tests centered on stack-pointer immediates. Symbols/config: `addi $sp` at `-512/511`, `lwi/swi` near `508`. Integration role: narrows coverage to SP-relative forms and signed immediate limits. Risks/study: exact edge values suggest regression-driven cases.
