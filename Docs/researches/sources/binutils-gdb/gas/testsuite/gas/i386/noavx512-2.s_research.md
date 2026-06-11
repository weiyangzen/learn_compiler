# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noavx512-2.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noavx512-2.s`
Purpose: focused AVX512VL disable test, including AVX10.1 profile variants and a couple Intel-syntax `vfpclass*` lines. Important symbols/config: `.irp isa, default, .avx10.1/256, .avx10.1/128, .noavx512vl`; integration role: checks VL-sized EVEX gating separately from full-width ZMM support; risks/study notes: AVX10 profile spellings are a key modern detail.
