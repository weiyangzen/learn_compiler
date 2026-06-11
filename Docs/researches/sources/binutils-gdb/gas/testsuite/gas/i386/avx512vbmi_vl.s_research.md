# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi_vl.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi_vl.s`
Purpose: VL coverage for `AVX512VBMI` byte permute and multishift instructions. It mirrors zmm tests using xmm/ymm widths, includes mask/zero behavior, memory forms, and lane-sized broadcasts, and therefore verifies GAS width-sensitive EVEX encoding paths. Study note: `vpermb`, `vpermi2b`, and `vpermt2b` lack broadcast cases, while `vpmultishiftqb` includes them, reflecting different operand semantics.
