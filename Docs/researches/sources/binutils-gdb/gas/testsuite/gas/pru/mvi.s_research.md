# Research: sources/binutils-gdb/gas/testsuite/gas/pru/mvi.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/mvi.s`
Purpose: PRU MVI instruction addressing-mode coverage. Symbols/config: `mvib/mvid/mviw` with memory-indirect forms `*r1.b0`, `*--r1.b0`, `*r1.b0++`, and register destinations. Integration role: validates pre/post increment/decrement memory syntax. Risks/study: this is the key file for PRU pointer-side-effect grammar.
