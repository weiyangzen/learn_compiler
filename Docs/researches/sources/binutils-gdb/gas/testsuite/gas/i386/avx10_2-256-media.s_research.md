# Research: sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-media.s

Source group: `group-000229-fcf3b9187933`
Grouped report: `Docs/researches/groups/group-000229-fcf3b9187933_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/avx10_2-256-media.s`
Purpose: media and dot-product coverage for AVX10.2/256. Important config/symbols: `.irp` over `vpdpb*`, `vpdpw*`, plus `vdpphps` and `vmpsadbw`, with masks, broadcasts, and boundary displacements in both syntaxes. Dependencies/integration: validates EVEX-promoted packed integer/fp16 media ops under 128/256-bit widths. Risks/study notes: signedness suffix composition (`ss/su/uu` and optional trailing `s`) is easy to regress in mnemonic tables.
