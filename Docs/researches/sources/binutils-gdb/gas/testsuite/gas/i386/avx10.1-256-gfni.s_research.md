# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-gfni.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-gfni.s`
Purpose: AVX10.1/256 + GFNI compatibility wrapper. Important config/symbols: `.arch .avx10.1/256`, `.arch .gfni`, `.include "avx512vl_gfni.s"`. Dependencies/integration: confirms GFNI VL instructions are available when both AVX10.1/256 and GFNI are enabled. Risks/study notes: only architecture layering is visible here.
