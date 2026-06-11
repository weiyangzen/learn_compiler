# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/align.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/align.s`
Purpose: `.comm` alignment semantics on PPC. Symbols/config: commons `default_align_4`, `align_1`, `align_2`, `align_4`, `align_8` with third arg values `1..4`. Integration role: tests how gas interprets explicit common alignment exponents. Risks/study: note the third `.comm` argument is alignment power, not byte count, on this target syntax.
