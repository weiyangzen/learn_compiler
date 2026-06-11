# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bf16_vl-inval.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bf16_vl-inval.s`
- Purpose: negative coverage for illegal AVX512{BF16,VL} XMM-width `vcvtneps2bf16` memory forms.
- Important symbols/config: `_start:` and `.intel_syntax noprefix`; tests masked and Disp8-like memory operands for `%xmm30`.
- Dependencies: depends on GAS rejecting operand-width/encoding combinations that look syntactically plausible.
- Integration role: complements the positive VL BF16 file by pinning down disallowed XMM memory-source cases.
- Risks: only one mnemonic is exercised; if other BF16 VL instructions share the same constraint, they are not covered here.
- Study notes: the file name signals “inval”, and the chosen displacements imply the invalidity is not just syntax but encoding-width legality.
