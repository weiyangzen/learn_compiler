# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps-warn.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4fmaps-warn.s`
Purpose: warning-oriented semantic test for invalid register-group usage on AVX512_4FMAPS instructions. Important config/symbols: enumerates `v4fmaddps`, `v4fnmaddps`, `v4fmaddss`, `v4fnmaddss` over `%zmm0`..`%zmm4` or `%xmm0`..`%xmm4`. Dependencies/integration: checks register-group validation beyond ordinary syntax parsing. Risks/study notes: expected warnings are external; this file exists to make the assembler complain.
