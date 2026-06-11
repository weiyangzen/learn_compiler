# Research: sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-6.s

Source group: `group-000249-2e0093f44707`
Grouped report: `Docs/researches/groups/group-000249-2e0093f44707_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/x86-64-optimize-6.s`
Purpose: AVX512VL version of the explicit-EVEX optimization override tests. Important items: `.arch .avx512vl`, included baseline corpus, then `{evex}` moves and logicals. Integration role: confirms override behavior in a feature-set where more than one encoding family is legal. Risks/study notes: compare with `optimize-5` and `optimize-2b`.
