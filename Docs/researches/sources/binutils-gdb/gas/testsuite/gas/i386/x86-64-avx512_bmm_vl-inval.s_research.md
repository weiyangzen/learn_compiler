# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl-inval.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm_vl-inval.s`
- Purpose: negative coverage for illegal XMM-width use of BMM multiply-accumulate instructions under AVX512VL.
- Important symbols/config: minimal `_start:` body with just `vbmacor16x16x16` and `vbmacxor16x16x16` on XMM registers.
- Dependencies: relies on GAS knowing that VL support does not extend these two instructions down to XMM width.
- Integration role: semantic guardrail paired with the positive VL file.
- Risks: does not test YMM illegality because YMM is legal in the VL positive file; unary `vbitrevb` invalid cases are not covered here.
- Study notes: a very targeted file; the absence of extra forms shows the width itself is the issue.
