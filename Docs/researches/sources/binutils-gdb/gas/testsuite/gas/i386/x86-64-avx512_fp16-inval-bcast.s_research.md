# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-bcast.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-bcast.s`
- Purpose: negative coverage for illegal broadcast counts on AVX512-FP16 instructions.
- Important symbols/config: `_start:` and `.intel_syntax noprefix`; mixes conversion, compare, FMA, and complex arithmetic instructions with intentionally wrong `{1toXX}` sizes.
- Dependencies: depends on GAS validating broadcast multiplicity against element width and vector length, not just accepting `{1toN}` syntactically.
- Integration role: semantic rejection test for one of the more error-prone EVEX features in the FP16 extension.
- Risks: diagnostics may vary by mnemonic; without expected stderr we only know the high-level invalidity from comments.
- Study notes: good file for learning which broadcast sizes belong to half, single, and complex-half operand families.
