# Research: sources/binutils-gdb/sim/testsuite/bfin/c_cc2dreg.s

Source group: `group-000643-c4d1e0e12da2`
Grouped report: `Docs/researches/groups/group-000643-c4d1e0e12da2_research.md`

## `sources/binutils-gdb/sim/testsuite/bfin/c_cc2dreg.s`
Purpose: Tests moving condition code into/from general registers and toggling it. Key items: `CC = Rn`, `Rn = CC`, repeated `!CC`, and expected scalarized boolean values in `R0`-`R7`. Integration role: CC register-transfer semantics. Risks/study notes: concise and easy to diagnose.
