# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/zvkn.s

Source group: `group-000264-572e7110b15a`
Grouped report: `Docs/researches/groups/group-000264-572e7110b15a_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/zvkn.s`
Purpose: positive umbrella test for vector NIST crypto subset composition. Symbols/config: mixes `vaesdf`, `vsha2ch`, and shared bitmanip ops (`vandn`, rotates, reverses). Dependencies/integration: verifies aggregated extension enables all constituent opcodes. Risks/study: important for feature composition, not just individual opcodes.
