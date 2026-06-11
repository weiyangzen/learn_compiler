# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_bmm.s`
Purpose: positive AVX512_BMM coverage without VL. Important config/symbols: `.arch .noavx512vl`, `vbmacor16x16x16`, `vbmacxor16x16x16`, and masked `vbitrevb` with boundary displacements. Dependencies/integration: tests new bit-matrix multiply/bit-reverse opcode acceptance in zmm-only mode. Risks/study notes: AT&T-only in the visible snippet, so syntax-mode coverage is narrower than many neighboring files.
