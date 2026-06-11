# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/auipc-x0.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/auipc-x0.s`
Purpose: regression around `auipc x0`. Symbols/config: label `target`, `.skip 64`, `auipc x0, 0`, `lw x0, 0(x0)`. Integration role: checks assembler permits x0 destination even though the result is discarded. Risks/study: likely tied to relaxation/compression or disassembly behavior.
