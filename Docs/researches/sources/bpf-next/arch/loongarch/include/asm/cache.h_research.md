# Research: sources/bpf-next/arch/loongarch/include/asm/cache.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/cache.h`
Small cache-geometry and alignment header. It exports `L1_CACHE_SHIFT/BYTES`, `ARCH_DMA_MINALIGN`, and `__read_mostly`. Integration is broad but passive; the only real study point is that DMA minimum alignment is fixed at 16 regardless of L1 line size.
