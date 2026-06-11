# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-2.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-2.s`
Purpose: AVX10.1/256 wrapper for AVX-512BW VL tests. Important config/symbols: same two `.arch` directives, then `.include "avx512bw_vl.s"`. Dependencies/integration: ensures BW VL mnemonics remain legal when exposed through AVX10.1/256. Risks/study notes: coverage detail is external; useful mainly as a compatibility toggle.
