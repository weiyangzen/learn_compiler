# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi2_vl.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512vbmi2_vl.s`
Purpose: tests `AVX512{VBMI2,VL}` xmm/ymm forms across the same compress/expand and shift families. Important configuration is width-specific disp8 and broadcast coverage (`{1to4}`, `{1to8}`, `{1to2}`), plus both syntax modes. Integration role is verifying that VL variants use the correct tuple scaling and masks without requiring zmm width; risk/study note: matrix-style coverage is strong, but repetitive structure makes omissions hard to spot manually.
