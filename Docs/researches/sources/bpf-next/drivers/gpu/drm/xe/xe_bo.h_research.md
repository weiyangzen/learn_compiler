# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo.h`
- Purpose: public BO API and policy header for the Xe driver.
- Important symbols/configuration: BO flags (`XE_BO_FLAG_*`), memory-type aliases (`XE_PL_*`), purgeability enum `xe_madv_purgeable_state`, creation/pin/migrate APIs, helpers like `xe_bo_is_pinned()`, `xe_bo_is_purged()`, `xe_bo_madv_is_dontneed()`, `xe_bo_size()`, `xe_bo_ggtt_addr()`, deferred put helpers.
- Dependencies: exposes contracts against `xe_vm`, `xe_ggtt`, TTM, dma-resv, and SR-IOV/CCS-related state stored in `struct xe_bo`.
- Integration role: defines the driver-wide BO ABI for internal callers; most of `xe_bo.c`, suspend code, VM code, and debug paths build against these declarations and flag encodings.
- Risks: comments explicitly require some flag bits to remain contiguous; many inline helpers require the BO lock; deferred put helpers exist because final freeing can sleep/allocate, so misuse in atomic/reclaim contexts is dangerous.
- Study notes: the flag namespace is the key index into the `.c` logic. Read this header first before tracing placement, pinning, or GEM create behavior.
