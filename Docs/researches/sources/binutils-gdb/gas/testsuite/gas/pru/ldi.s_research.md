# Research: sources/binutils-gdb/gas/testsuite/gas/pru/ldi.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/pru/ldi.s`
Purpose: PRU immediate-load coverage including relocations. Symbols/config: external `var1`, `ldi32`, `ldi`, `%pmem(foo)`, symbol load into `r16`. Integration role: checks ordinary immediates, PMEM relocation syntax, and 32-bit symbol loads. Risks/study: `%pmem()` is the target-specific syntax to remember.
