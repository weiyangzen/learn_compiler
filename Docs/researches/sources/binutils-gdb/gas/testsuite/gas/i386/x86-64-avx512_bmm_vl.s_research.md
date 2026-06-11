# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl.s`
- Purpose: positive coverage for legal AVX512_BMM + AVX512VL forms.
- Important symbols/config: label `bmm:`; uses YMM for `vbmacor16x16x16`/`vbmacxor16x16x16` and both XMM/YMM for `vbitrevb`, including masked unary forms and Disp8 boundaries.
- Dependencies: depends on GAS width-specific feature gating and EVEX mask parsing for VL encodings.
- Integration role: demonstrates the subset of BMM instructions that actually participate in VL, complementing both the non-VL file and the XMM-invalid file.
- Risks: no Intel-syntax mirror; no raw `.insn` checks for VL encodings.
- Study notes: contrast this with `x86-64-avx512_bmm.s`: `vbitrevb` scales to XMM/YMM, but the MAC ops stop at YMM under VL.
