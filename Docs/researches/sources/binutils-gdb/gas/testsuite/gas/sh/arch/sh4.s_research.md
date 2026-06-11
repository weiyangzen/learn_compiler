# Research: sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4.s

Source group: `group-000266-33c6b0a9396e`
Grouped report: `Docs/researches/groups/group-000266-33c6b0a9396e_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/sh/arch/sh4.s`
- Purpose: generated positive test for full `sh4`, combining SH4 integer/system/cache features with advanced floating-point, vector, and matrix instructions.
- Important symbols/configuration: `.section .text`, label `sh4:`, explicit SH4 additions are `fipr`, `frchg`, `fsca`, `fsrra`, and `ftrv`. Inherited FP coverage also includes double-precision and register-bank-sensitive forms such as `dr`, `xd`, `fv`, and `xmtrx`.
- Dependencies: generated from opcode metadata across many ancestor architectures; relies on GAS understanding both integer and rich FP operand classes.
- Integration role: acts as the broadest visible SH4 feature acceptance test, validating vector/matrix FP instructions on top of SH4 no-FPU system instructions and earlier SH2E/SH3E FP subsets.
- Risks and study notes: this file mixes many alias-like or encoding-overloaded FP forms, so architecture gating bugs are more likely than syntax bugs. `frchg`/`fschg` and `dr`/`xd` forms are especially worth studying because they reflect register-bank/view changes rather than simple new mnemonics.
