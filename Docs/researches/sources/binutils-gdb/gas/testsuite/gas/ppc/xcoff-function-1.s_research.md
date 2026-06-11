# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-function-1.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/xcoff-function-1.s`
Purpose: `.function` directive semantics in XCOFF. Symbols/config: `.foo` and `.bar` in `.text[PR]`, first `.function` without explicit size, second with `E..bar-.bar`. Integration role: checks default-size inference versus explicit size operand. Risks/study: comments spell out expected interpretation.
