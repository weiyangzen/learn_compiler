# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-3.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10.1-256-3.s`
Purpose: AVX10.1/256 wrapper for AVX-512DQ VL tests. Important config/symbols: `.arch generic32`, `.arch .avx10.1/256`, `.include "avx512dq_vl.s"`. Dependencies/integration: checks DQ VL instruction acceptance via AVX10.1. Risks/study notes: another thin architecture-mapping file; behavior is dominated by the included fragment.
