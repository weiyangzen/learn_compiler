# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl-opts.s

Source group: `group-000243-288b7ba0d56b`
Grouped report: `Docs/researches/groups/group-000243-288b7ba0d56b_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512bw_vl-opts.s`
This file is a narrow AVX-512BW+VL syntax/options test focused on `vmovdqu8` and `vmovdqu16` swap-option spellings.

- Purpose: verify that `vmovdqu8`/`vmovdqu16` assemble correctly both with and without the `.s` suffix, across VL-sized vector forms.
- Important symbols/configuration: `.text`, `_start:`, and `.intel_syntax noprefix`. The comment `# Check 64bit AVX512{BW,VL} swap instructions` frames the file as an options/alias test rather than a full opcode sweep.
- Coverage is limited but systematic: `xmm` and `ymm` destinations/sources, plain/masked/zero-masked forms, then the same cases repeated in Intel syntax. No memory operands appear here.
- Dependencies visible in the file: assembler recognition of AVX-512VL-width encodings, opmask decorators, and acceptance of the `.s` suffixed mnemonic variants.
- Integration role: this is a focused regression guard for mnemonic-option parsing, likely complementing broader AVX-512BW/VL opcode tests elsewhere in the testsuite.
- Risks: because it only covers register forms for two mnemonics, it will not catch memory-form or broader EVEX encoding regressions; the repeated lines suggest deliberate alias checking, but the expected distinction between plain and `.s` forms is external to this file.
- Study notes: the main thing to inspect is not opcode diversity but spelling acceptance: same operand shapes are intentionally duplicated to compare base mnemonic vs `.s` mnemonic under both syntaxes.
