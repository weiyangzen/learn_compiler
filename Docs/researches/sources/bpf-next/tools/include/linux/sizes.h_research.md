# Research: sources/bpf-next/tools/include/linux/sizes.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/linux/sizes.h`
Purpose: canonical size macros for powers of two from bytes through gigabytes.

Important symbols/configuration: `SZ_1`..`SZ_4G`; `SZ_4G` uses `_AC(..., ULL)` from `linux/const.h` to preserve width.

Dependencies/integration: shared constant vocabulary for buffer/page/device sizing.

Risks/study notes: pure macro header; width correctness matters when used in 32-bit code.
