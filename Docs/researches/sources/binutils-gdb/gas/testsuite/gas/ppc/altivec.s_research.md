# Research: sources/binutils-gdb/gas/testsuite/gas/ppc/altivec.s

Source group: `group-000262-f0c119402536`
Grouped report: `Docs/researches/groups/group-000262-f0c119402536_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/ppc/altivec.s`
Purpose: positive AltiVec opcode coverage. Symbols/config: `#as: -m601 -maltivec`, large set of vector load/store, permutation, arithmetic, comparison, crypto-like FP, and alias forms (`vmr`, `vnot`). Integration role: validates enabling and encoding of baseline AltiVec instructions and pseudo-aliases. Risks/study: watch alias patterns where a simpler mnemonic is just a special-case `vor`/`vnor`.
