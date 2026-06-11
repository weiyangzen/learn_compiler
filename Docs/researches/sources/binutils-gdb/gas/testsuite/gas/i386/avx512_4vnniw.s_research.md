# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx512_4vnniw.s`
Purpose: positive AVX512_4VNNIW coverage. Important config/symbols: `vp4dpwssd` and `vp4dpwssds`, mask/zero decorators, displacement edge cases, and Intel XMMWORD memory spelling. Dependencies/integration: validates grouped-register operand encoding plus disp8 behavior. Risks/study notes: structurally parallel to `avx512_4fmaps.s`, so differences are mainly ISA-specific.
