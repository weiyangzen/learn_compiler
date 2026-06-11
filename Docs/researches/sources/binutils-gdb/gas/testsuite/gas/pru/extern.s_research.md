# Research: sources/binutils-gdb/gas/testsuite/gas/pru/extern.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/extern.s`
Purpose: relocation dump test for external calls. Symbols/config: `.extern myextfunc`, `call myextfunc`. Integration role: exercises PRU external-call relocation generation (`U16_PMEMIMM` per comment). Risks/study: tiny but ABI-relevant.
