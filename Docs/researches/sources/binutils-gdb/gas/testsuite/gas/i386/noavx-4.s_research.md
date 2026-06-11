# Research: sources/binutils-gdb/gas/testsuite/gas/i386/noavx-4.s

Source group: `group-000238-e266f9066d54`
Grouped report: `Docs/researches/groups/group-000238-e266f9066d54_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/noavx-4.s`
Purpose: `.noavx2` interaction test with AVX512VL-enabled encodings and plain AVX forms. Important symbols/config: `.arch .avx512vl`, then `.arch .noavx2`; integration role: ensures disabling AVX2 does not necessarily disable all vector encodings the same way, especially with AVX-512VL in play; risks/study notes: useful for feature-dependency edge cases.
