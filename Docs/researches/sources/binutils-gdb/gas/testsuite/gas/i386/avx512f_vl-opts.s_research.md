# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl-opts.s

Source group: `group-000235-f54f2d5d0a08`
Grouped report: `Docs/researches/groups/group-000235-f54f2d5d0a08_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512f_vl-opts.s`
Purpose: Parser/encoding coverage for 32-bit AVX-512F+VL move instructions, specifically testing acceptance of the `.s` mnemonic suffix alongside masked and zero-masked register forms.

Important symbols/configuration:
- Instruction families covered: `vmovapd`, `vmovaps`, `vmovdqa32`, `vmovdqa64`, `vmovdqu32`, `vmovdqu64`, `vmovupd`, `vmovups`.
- Width variants are exercised for both `xmm` and `ymm`.
- Each form appears with and without `.s`, and with `{%k7}` / `{%k7}{z}` in AT&T syntax, then `k7` / `k7{z}` in Intel syntax after `.intel_syntax noprefix`.
- The file is register-to-register only; there are no memory operands.

Dependencies: Requires GAS mnemonic parser support for optional `.s` suffixes on these AVX-512 VL move instructions, plus proper handling of mask/zero decorators in both syntaxes.

Integration role: This is a dialect/options regression test. It is less about data movement semantics and more about whether alias/suffix parsing normalizes to the correct opcode forms for VL-sized masked moves.

Risks:
- Heavy repetition makes the exact distinction under test easy to miss: `.s` acceptance is the main variable.
- No memory forms means load/store swap behavior is only partially covered despite the header comment mentioning “swap instructions.”
- Because only valid examples are shown, ambiguity or rejection behavior for unsupported suffix combinations is not tested here.

Study notes:
- The duplication between non-`.s` and `.s` forms strongly suggests GAS supports alternate mnemonic spellings or parsing options that must remain stable.
- Since all operands are registers, this file isolates parser acceptance from addressing/disp encoding complexity.
