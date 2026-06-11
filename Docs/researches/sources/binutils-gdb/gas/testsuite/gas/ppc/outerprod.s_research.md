# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/outerprod.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/outerprod.s`
Purpose: very broad MMA/outer-product instruction coverage. Symbols/config: accumulator moves/zeroing, many `xvi*ger*`, `xvf*ger*`, BF16/F16/F32/F64 families, plus prefixed/predicate-modified `pmx*`/`pmdmx*` forms. Integration role: validates modern matrix extension mnemonics, ACC register use, and extra immediate/predicate operands. Risks/study: this is effectively an MMA syntax corpus.
