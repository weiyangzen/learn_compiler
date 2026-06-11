# Research: sources/bpf-next/drivers/gpu/drm/gma500/mmu.c

Source group: `group-001642-fedce81a4984`
Grouped report: `Docs/researches/groups/group-001642-fedce81a4984_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/mmu.c`
- Purpose: implements SGX-side MMU/page-directory management for PSB/GMA500: driver init/takedown, page directory/context programming, PTE insertion/removal, and cache/TLB flushes.
- Key symbols/config: `psb_mmu_driver_init()` sets `bif_ctrl`, `needs_tlbflush`, optional `clflush` capability; `psb_mmu_alloc_pd()` builds a page directory plus dummy PT/page for invalid mappings; `psb_mmu_insert_pages()`, `psb_mmu_insert_pfn_sequence()`, `psb_mmu_remove_*()` manipulate PTs under `rw_semaphore` + spinlock; `psb_mmu_flush()` and `psb_mmu_flush_pd_locked()` hit SGX BIF control registers.
- Dependencies/integration/risks: tightly coupled to SGX MMIO macros in `psb_drv.h`, page APIs, and x86 `cpuid`/`clflush`; `psb_drv.c` creates default and page-fault PDs, maps stolen memory, and binds contexts 0/1. Study risks: lock ordering is subtle (`sem` before page-table spinlock); code uses `kmap_atomic`/`kmap_local_page` mixtures and manual PT lifetime accounting (`pt->count`) so underflow/leak bugs would be serious.
