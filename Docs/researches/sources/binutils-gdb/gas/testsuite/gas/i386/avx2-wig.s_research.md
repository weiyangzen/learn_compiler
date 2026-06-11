# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx2-wig.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx2-wig.s`
Purpose: compact AVX2 WIG coverage in AT&T syntax only. Important config/symbols: `_start` and a dense list of YMM integer ops, broadcasts, moves, shifts, shuffles, and arithmetic that should ignore W in encoding selection. Dependencies/integration: good sanity pass over AVX2 opcode-table enablement without syntax-mode noise. Risks/study notes: narrower than `avx2.s`, but easier to use as a focused regression target.
