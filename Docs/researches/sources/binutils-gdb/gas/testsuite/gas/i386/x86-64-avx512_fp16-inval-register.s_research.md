# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-register.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_fp16-inval-register.s`
- Purpose: negative mnemonic-level coverage for FP16 complex arithmetic when destination and source operands alias illegally.
- Important symbols/config: `_start:` only; uses `vfcmaddcph`, `vfcmaddcsh`, `vfmaddcph`, `vfmaddcsh`, `vfcmulcph`, `vfcmulcsh`, `vfmulcph`, `vfmulcsh`.
- Dependencies: depends on GAS semantic operand checks during normal mnemonic parsing, including SAE-decorated variants.
- Integration role: front-end counterpart to `x86-64-avx512_fp16-bad.s`, ensuring user-facing syntax rejects the same aliasing errors.
- Risks: limited to register-equality failures; memory-source variants and other distinctness combinations are not explored.
- Study notes: these instructions appear to have stricter operand aliasing rules than ordinary ternary FP ops.
