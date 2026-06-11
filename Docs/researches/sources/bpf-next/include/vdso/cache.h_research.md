# Research: sources/bpf-next/include/vdso/cache.h

Source group: `group-003888-7885ad20fb5e`
Grouped report: `Docs/researches/groups/group-003888-7885ad20fb5e_research.md`

## `sources/bpf-next/include/vdso/cache.h`
Purpose: cacheline-size/alignment shims for vDSO code. It depends on `asm/cache.h` and defines `____cacheline_aligned` if missing; integration is mostly struct layout tuning.
