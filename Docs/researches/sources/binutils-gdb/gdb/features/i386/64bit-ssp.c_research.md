# Research: sources/binutils-gdb/gdb/features/i386/64bit-ssp.c

Source group: `group-000303-99bca8a43683`
Grouped report: `Docs/researches/groups/group-000303-99bca8a43683_research.md`

## `sources/binutils-gdb/gdb/features/i386/64bit-ssp.c`
Purpose: generated builder for 64-bit x86 user shadow stack pointer state. Important symbols/config: `pl3_ssp` as 64-bit `data_ptr`. Dependencies/integration: optional CET/SSP extension for AMD64 target descriptions. Risks/study: tiny additive feature; main concern is matching hardware/OS support detection.
