# Research: sources/binutils-gdb/gas/testsuite/gas/pru/warn_reglabel.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/warn_reglabel.s`
Purpose: warning test for labels that look like registers/subregisters. Symbols/config: labels `r30:` and `r1.b2:` before `nop`. Integration role: ensures assembler warns or handles ambiguous symbol names. Risks/study: lexer/symbol namespace edge case.
