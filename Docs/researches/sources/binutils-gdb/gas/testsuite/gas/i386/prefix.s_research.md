# Research: sources/binutils-gdb/gas/testsuite/gas/i386/prefix.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/prefix.s`
Purpose: massive prefix-ordering and prefix-interaction regression file covering segment, lock, rep/repnz, data16/addr16, SSE/AVX/VEX/EVEX, `pause`, `rdseed`, and raw-byte prefix sequences. Important symbols/config: implicit `foo` comment, many manual `.byte` prefixes, multiple syntax states, final alignment; integration role: core parser/encoder stress test for prefix precedence and normalization; risks/study notes: this is one of the highest-value files for understanding GAS prefix handling because it mixes “syntactic” prefixes, semantic prefixes, and VEX/EVEX descriptor prefixes.
