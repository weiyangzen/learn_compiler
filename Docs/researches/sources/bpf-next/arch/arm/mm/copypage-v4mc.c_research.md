# Research: sources/bpf-next/arch/arm/mm/copypage-v4mc.c

Source group: `group-000714-c1fee8538a48`
Grouped report: `Docs/researches/groups/group-000714-c1fee8538a48_research.md`

## `sources/bpf-next/arch/arm/mm/copypage-v4mc.c`
Purpose: ARMv4 mini-dcache copy/clear implementation that remaps the source page through a special minicache virtual address to avoid thrashing the main data cache. Important symbols/config: `minicache_pgprot`, `minicache_lock`, `COPYPAGE_MINICACHE`, `v4_mc_copy_user_highpage()`, `v4_mc_clear_user_highpage()`, `v4_mc_user_fns`; it uses `PG_dcache_clean` and `__flush_dcache_folio()` before installing a temporary top-level PTE. Integration/risk/study notes: depends on `set_top_pte()`/top PMD scratch space from `mm.h`; the global lock and single fixed alias make concurrency manageable, but this path is sensitive to aliasing correctness and the guarantee that ARMv4 supports the invalidate-D-line instruction.
