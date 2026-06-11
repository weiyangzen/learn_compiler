# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vpclmulqdq.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-vpclmulqdq.s`
Purpose: AVX10.1/256 + VPCLMULQDQ compatibility wrapper. Important config/symbols: `.arch .vpclmulqdq`, `.include "avx512vl_vpclmulqdq.s"`. Dependencies/integration: validates that carry-less multiply VL forms compose correctly with AVX10.1/256. Risks/study notes: no standalone instruction samples here.
