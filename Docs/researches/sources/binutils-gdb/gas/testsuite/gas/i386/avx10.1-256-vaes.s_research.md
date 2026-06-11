# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vaes.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vaes.s`
Purpose: AVX10.1/256 + VAES compatibility wrapper. Important config/symbols: `.arch .vaes`, `.include "avx512vl_vaes.s"`. Dependencies/integration: exercises VAES VL availability through AVX10.1/256. Risks/study notes: another setup-only file; real mnemonic coverage is external.
