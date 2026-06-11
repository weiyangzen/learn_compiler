# Research: sources/binutils-gdb/gas/testsuite/gas/arc/regnames.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/regnames.s`
Purpose: ambiguity test between labels and register names. Important symbols/config: labels `r0:`/`r1:`, expressions `@r1-@r0`, `@gp`, and SDA relocation. Dependencies: lexer/parser symbol-vs-register disambiguation. Integration role: prevents reserved-name collisions from breaking label handling. Risks/study: high-value parser edge case.
