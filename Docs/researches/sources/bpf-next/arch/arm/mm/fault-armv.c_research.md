# Research: sources/bpf-next/arch/arm/mm/fault-armv.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/fault-armv.c`
Purpose: older-ARM cache/write-buffer fault-side helpers, primarily for pre-ARMv6 aliasing/cache-coherency management during PTE installation. Important symbols/config: `shared_pte_mask`, pre-v6 `update_mmu_cache_range()`, `make_coherent()`, `adjust_pte()`, `do_adjust_pte()`, and boot-time probe `check_writebuffer_bugs()` that may downgrade shared mappings to uncached if physical aliasing is detected. Integration/risk/study notes: this code is compiled only for older ARM generations and interacts with mapping trees, page-table locks, outer cache, and `PG_dcache_clean`; study the lock commentary carefully, because it explains why some configs cannot support split page-table locks.
