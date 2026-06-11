# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-opts.s

Source group: `group-000231-f4023a1a44b9`
Grouped report: `Docs/researches/groups/group-000231-f4023a1a44b9_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512bw-opts.s`
- Purpose: focused option-form test for AVX512BW move mnemonics, especially `.s` suffixed variants of `vmovdqu8` and `vmovdqu16`.
- Important symbols/configuration: `.text`, `_start`, and mirrored AT&T/Intel syntax blocks; only register-to-register forms appear.
- Visible dependencies: ZMM registers and optional writemask/zeroing decorators; no memory operands or immediates.
- Integration role: likely validates assembler acceptance of the `.s` mnemonic spelling alongside the base form without introducing addressing noise.
- Risks: repeated duplicate cases mean this file is easy to bloat without adding coverage; because it lacks memory/disp cases, it only protects mnemonic-option parsing, not full encoding breadth.
- Study notes: this is the narrowest file in the set. Treat it as a spelling/options regression, not an ISA-surface survey.
