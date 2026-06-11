# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/astest64.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/astest64.s`
Purpose: 64-bit counterpart to `astest.s`. Symbols/config: same `x/y/z/four`, `foo/a/b/apfour`, branch and `.long` expressions. Integration role: symbol-arithmetic/regression coverage under PPC64. Risks/study: keeps the expression set broad while avoiding section-reordering differences from `astest2*`.
