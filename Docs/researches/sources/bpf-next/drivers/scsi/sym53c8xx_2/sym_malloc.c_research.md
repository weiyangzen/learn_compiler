# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_malloc.c

Source group: `group-003283-635b679413ef`
Grouped report: `Docs/researches/groups/group-003283-635b679413ef_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_malloc.c`
Purpose: implements the driver’s private buddy-like allocator and DMA-aware pool management for `sym53c8xx_2`.

Important symbols/configuration:
- `___sym_malloc()` / `___sym_mfree()` implement power-of-two suballocation within `SYM_MEM_CLUSTER_SIZE` clusters using `mp->h[]` free lists.
- `__sym_calloc2()` zeroes allocations and optionally logs/warns; `__sym_mfree()` is the verbose wrapper.
- `mp0` is the default non-DMA pool backed by page allocation macros from `sym_hipd.h`.
- DMA pools are created per `m_pool_ident_t` using `___get_dma_pool()` / `___cre_dma_pool()`, with cluster-to-bus mappings tracked in `mp->vtob[]`.
- Public entry points: `__sym_calloc_dma()`, `__sym_mfree_dma()`, `__vtobus()`.

Dependencies:
- Types and helper macros from `sym_glue.h` / `sym_hipd.h`: `m_pool_p`, `m_vtob_p`, `SYM_MEM_*`, `VTOB_HASH_CODE`, `sym_m_get_dma_mem_cluster`, `sym_m_free_dma_mem_cluster`.
- Linux locking via `DEFINE_SPINLOCK` and `spin_lock_irqsave`.

Integration role:
- Supplies aligned, cluster-backed memory for script-visible/DMA-visible structures where natural alignment and stable bus translation matter.
- Supports multiple DMA constraint domains by segregating pools on `dev_dmat`.
- `__vtobus()` is the address translation path used by driver code when turning in-cluster virtual pointers into DMA addresses.

Risks:
- Allocator is simple and intentionally not fast; fragmentation or misuse of size arguments can break buddy merging.
- Correct free requires passing the same `size` class used at allocation time.
- `__vtobus()` panics if translation metadata is missing, so any lifetime bug in DMA pool bookkeeping is fatal.
- Global spinlock serializes all alloc/free/translation activity.

Study notes:
- The allocator’s main value is alignment and stable cluster ownership, not general-purpose efficiency.
- Pool teardown under `SYM_MEM_FREE_UNUSED` depends on `mp->nump`; track that counter when reviewing leak scenarios.
- Read alongside the pool definitions in `sym_hipd.h` to understand how non-DMA and DMA pools differ.
