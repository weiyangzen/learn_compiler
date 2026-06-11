# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw-warn.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw-warn.s`
Purpose: warning test for invalid register-group use on AVX512_4VNNIW instructions. Important config/symbols: `vp4dpwssd` and `vp4dpwssds` across `%zmm0`..`%zmm4`. Dependencies/integration: assembler must reject semantically invalid grouped-register starts. Risks/study notes: like other `-warn` files, no expected output is embedded.
