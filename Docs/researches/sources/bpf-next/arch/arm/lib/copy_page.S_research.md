# Research: sources/bpf-next/arch/arm/lib/copy_page.S

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/lib/copy_page.S`
Highly optimized `copy_page()` for full-page kernel copies using cache-line-sized bursts and optional prefetch (`PLD`). It depends on `PAGE_SZ` and `L1_CACHE_BYTES`; the implementation is throughput-oriented and assumes page-sized aligned buffers.
