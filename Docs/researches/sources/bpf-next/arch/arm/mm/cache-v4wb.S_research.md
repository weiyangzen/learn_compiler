# Research: sources/bpf-next/arch/arm/mm/cache-v4wb.S

Source group: `group-000713-a87269b3b489`
Grouped report: `Docs/researches/groups/group-000713-a87269b3b489_research.md`

## `sources/bpf-next/arch/arm/mm/cache-v4wb.S`
ARMv4 write-back cache backend for SA110/SA1100-class CPUs, with explicit line-size/cache-size constants, whole-cache flush through a `flush_base` buffer walk, and range/DMA/coherency operations. Important symbols are `CACHE_DSIZE`, `CACHE_DLIMIT`, `flush_base`, and the `v4wb_*` maintenance routines. It integrates as `CPU_CACHE_V4WB`, with DMA helpers distinguishing clean/invalidate/flush by transfer direction. Risks/study notes: whole-cache flushing relies on touching memory at `FLUSH_BASE`/`FLUSH_BASE_MINICACHE`, so platform mappings matter; thresholds are benchmark-derived and performance-sensitive.
