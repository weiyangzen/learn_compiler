# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-evex-promote.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-evex-promote.s`
Purpose: verifies that AVX10.2 can promote certain VNNI and `vmpsadbw` instructions to EVEX encodings. Important config/symbols: `.arch .avx10.2/256`, `.arch .avx_vnni_int16`, `.arch .avx_vnni_int8`, with paired plain and `{evex}` forms. Dependencies/integration: tests encoder-selection logic, not just mnemonic legality. Risks/study notes: ambiguous default encoding choice is the likely failure mode here.
