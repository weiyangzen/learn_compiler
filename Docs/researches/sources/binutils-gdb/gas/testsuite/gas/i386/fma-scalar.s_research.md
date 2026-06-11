# Research: sources/binutils-gdb/gas/testsuite/gas/i386/fma-scalar.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/fma-scalar.s`
- Purpose: tests AVX scalar FMA3 mnemonics for `sd` and `ss` forms in AT&T and Intel syntax.
- Important symbols/config: `_start`; complete 132/213/231 permutation coverage across `vfmadd*`, `vfmsub*`, `vfnmadd*`, `vfnmsub*`; Intel syntax accepts explicit `PTR` and bare memory operands.
- Dependencies/integration: stresses operand-order parsing, scalar memory width selection, and FMA3 permutation-specific opcode selection.
- Risks/study notes: dense but regular; best read as an operand-order matrix rather than instruction semantics.
