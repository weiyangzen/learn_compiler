# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-sm4-inval.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-sm4-inval.s`
Purpose: negative test for SM4 when AVX10.2 is explicitly disabled. Important config/symbols: `.arch .noavx10.2`, then illegal zmm and `{evex}` xmm/ymm `vsm4key4`/`vsm4rnds4` forms. Dependencies/integration: ensures feature gating rejects SM4 under the wrong architecture. Risks/study notes: expected diagnostics are not shown, so this relies on external `.d` expectation files.
