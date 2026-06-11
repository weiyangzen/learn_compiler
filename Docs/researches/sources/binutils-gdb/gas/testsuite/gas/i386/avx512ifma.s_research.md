# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512ifma.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512ifma.s`
Purpose: acceptance test for 32-bit `AVX512IFMA` zmm forms of `vpmadd52luq` and `vpmadd52huq`. It exercises masks, zeroing, full-memory operands, broadcast forms, and exact disp8/non-disp8 boundaries in both syntaxes; this integrates with GAS EVEX operand validation and compressed-displacement logic. Study note: the 8128/8192 and 1016/1024 thresholds are the key encoding edge cases.
