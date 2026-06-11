# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-miscs.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-miscs.s`
Purpose: zmm-wide miscellaneous AVX10.2 coverage centered on `vminmax*`. Important config/symbols: vector `vminmax{bf16,pd,ph,ps}`, some `{sae}` forms, and full-width broadcast variants. Dependencies/integration: exercises full-width scalar-control parsing and broadcast factor validation. Risks/study notes: narrower companion file includes scalar compare/move coverage; this one is focused on vector min/max scaling.
