# Research: sources/binutils-gdb/gas/testsuite/gas/nds32/alu-2.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/nds32/alu-2.s`
Purpose: second ALU/extended-ISA coverage set for NDS32. Symbols/config: multiply-accumulate, user-register access `mfusr/mtusr`, bit ops, clip/clz/clo, mismatch/search family, and reduced multiply variants. Integration role: extends parser/encoder coverage into DSP-like and special-register forms. Risks/study: `mfusr/mtusr` using `$pc` is notable system-register operand coverage.
