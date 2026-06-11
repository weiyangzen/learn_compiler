# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx256int.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx256int.s`
Purpose: exhaustive 256-bit integer AVX/VEX coverage in both syntaxes. Important config/symbols: large sets of packed arithmetic, compare, unpack, sign/zero extend, variable shifts from XMM controls, shuffle immediates, and `vpmovmskb`. Dependencies/integration: stresses VEX integer instruction parsing and YMM-width operand tables across AT&T/Intel orderings. Risks/study notes: highly repetitive monolith; excellent coverage map, poor failure locality.
