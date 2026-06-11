# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm_vl.s`
Purpose: positive VL companion for BMM. Important config/symbols: YMM `vbmacor16x16x16`/`vbmacxor16x16x16` plus XMM/YMM `vbitrevb`, masks, and disp8-style boundaries. Dependencies/integration: verifies which BMM instructions gain VL support and at what widths. Risks/study notes: notable asymmetry: `vbmac*` is YMM here, while `vbitrevb` exists at XMM and YMM.
