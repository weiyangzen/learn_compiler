# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-media.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-512-media.s`
Purpose: zmm-wide media/dot-product coverage. Important config/symbols: `.irp` for `vpdpb*`, `vpdpw*`, plus `vdpphps` and `vmpsadbw`, with `1to16` broadcasts and 8128/8192 displacement boundaries. Dependencies/integration: checks full-width EVEX operand parsing and compressed displacement scaling. Risks/study notes: structurally mirrors the 256-bit file; regressions often show up first as one width working and the other failing.
