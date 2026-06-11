# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vaes.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-512-vaes.s`
Purpose: AVX10.1 + VAES wrapper at 512-bit width. Important config/symbols: `.arch .vaes`, `.include "avx512f_vaes.s"`. Dependencies/integration: checks VAES full-width exposure via AVX10.1. Risks/study notes: thin but important for feature gating.
