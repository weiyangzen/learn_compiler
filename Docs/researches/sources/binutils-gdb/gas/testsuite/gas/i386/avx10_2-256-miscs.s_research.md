# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-miscs.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-miscs.s`
Purpose: mixed AVX10.2/256 coverage for new min/max, compare, and move forms. Important config/symbols: `vminmax{bf16,pd,ph,ps}`, scalar `vminmaxs{d,h,s}`, `vmovd(.s)`, `vmovw(.s)`, `vcomxs*`/`vucomxs*`, and SAE forms. Dependencies/integration: checks parser handling of immediates, SAE ordering, scalar vs vector mnemonics, and broadcast shapes. Risks/study notes: many nearly identical suffix families live here; it is a parser-differentiation test more than an algorithmic one.
