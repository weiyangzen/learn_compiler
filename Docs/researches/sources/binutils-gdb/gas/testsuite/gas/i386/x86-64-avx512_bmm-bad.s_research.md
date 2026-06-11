# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm-bad.s

Source group: `group-000241-b53fe887e509`
Grouped report: `Docs/researches/groups/group-000241-b53fe887e509_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512_bmm-bad.s`
- Purpose: low-level negative encoding test for illegal AVX512_BMM EVEX length settings.
- Important symbols/config: uses `.insn EVEX...` directly rather than mnemonic forms; comments document the intended illegal condition: `EVEX.L'L = 0`.
- Dependencies: depends on GAS `.insn` support and EVEX semantic validation after raw instruction construction.
- Integration role: catches backend validation bugs that mnemonic parsing alone cannot express, especially around reserved EVEX length combinations.
- Risks: very narrow; only two opcodes are checked and only through manual encoding.
- Study notes: `.insn` is used here specifically to bypass front-end mnemonic restrictions and probe forbidden encoded states.
