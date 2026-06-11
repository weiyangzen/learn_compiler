# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw-opts.s

Source group: `group-000242-5b5c5e6f853f`
Grouped report: `Docs/researches/groups/group-000242-5b5c5e6f853f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw-opts.s`
- Purpose: targeted option/syntax test for AVX512BW move mnemonics with and without the `.s` suffix.
- Important symbols/config: only `vmovdqu8` and `vmovdqu16` forms appear; the repeated `.s` variants are the main subject, alongside mask and zero-mask modifiers.
- Coverage focus: register-to-register `zmm` moves in both AT&T and Intel syntax, with plain, masked, and masked-zero variants for each mnemonic and `.s` suffix.
- Dependencies/integration: this depends on GAS recognizing `.s` as a valid mnemonic option/alias for these AVX512BW moves and emitting the same class of instruction across both syntax modes.
- Risks: extremely narrow scope; it does not test memory operands or distinguish behavior beyond parser acceptance, so encoding regressions outside register forms would not be caught here.
- Study notes: the duplication is intentional. This is less about ISA breadth and more about parser-option stability for suffixed mnemonic spellings.
