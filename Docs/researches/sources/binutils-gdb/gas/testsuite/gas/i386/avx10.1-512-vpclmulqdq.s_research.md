# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vpclmulqdq.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vpclmulqdq.s`
Purpose: AVX10.1 + VPCLMULQDQ wrapper at 512-bit width. Important config/symbols: `.arch .vpclmulqdq`, `.include "avx512f_vpclmulqdq.s"`. Dependencies/integration: verifies carry-less multiply full-width instructions under AVX10.1. Risks/study notes: all semantic coverage lives in the include.
