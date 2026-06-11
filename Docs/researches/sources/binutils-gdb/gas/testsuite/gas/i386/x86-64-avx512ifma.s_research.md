# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512ifma.s

Source group: `group-000247-d460923e7644`
Grouped report: `Docs/researches/groups/group-000247-d460923e7644_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-avx512ifma.s`
Purpose: validates 64-bit `AVX512IFMA` zmm forms for `vpmadd52luq` and `vpmadd52huq`. It explicitly covers writemasks, zeroing masks, full-memory vs broadcast `{1to8}`, and displacement boundaries around EVEX compressed-displacement limits. Integration role is to check feature-gated EVEX encoding in both AT&T and Intel syntax; risk/study note: good boundary coverage, but no negative cases or cross-feature gating here.
