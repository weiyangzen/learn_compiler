# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi2_vl.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512vbmi2_vl.s`
Purpose: VL companion for VBMI2, covering xmm/ymm forms and lane-specific broadcast counts. It checks that the assembler adjusts legal widths, disp8 scaling, and broadcast multiplicity for each variant while preserving mask/zero semantics in both syntaxes. Risk is especially high for width-dependent instruction legality, since the same mnemonic appears with multiple tuple rules.
