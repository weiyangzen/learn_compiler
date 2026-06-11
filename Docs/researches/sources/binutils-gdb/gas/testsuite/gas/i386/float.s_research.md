# Research: sources/binutils-gdb/gas/testsuite/gas/i386/float.s

Source group: `group-000237-b924295a2fc2`
Grouped report: `Docs/researches/groups/group-000237-b924295a2fc2_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/float.s`
- Purpose: broad x87 instruction-syntax coverage for arithmetic and compare mnemonics, including implicit/explicit stack operands and memory suffix variants.
- Important symbols/config: `.psize 0`; many x87 forms like `fadd`, `fsubr`, `fmulp`, `fucompp`, `fcomi`, and a final `.p2align 4,0`.
- Dependencies/integration: exercises GAS x87 mnemonic aliasing, suffix interpretation (`s/l` integer vs float memory forms), and stack-register operand ordering.
- Risks/study notes: good for parser coverage, but it does not show expected diagnostics here; some x87 mnemonics are historically ambiguous, so this file is useful for studying accepted canonical spellings.
