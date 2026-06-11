# Research: sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.c

Source group: `group-001791-72c1032e78a0`
Grouped report: `Docs/researches/groups/group-001791-72c1032e78a0_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/radeon_prime.c`
Purpose: PRIME/dma-buf interop for Radeon GEM buffer objects. It handles scatter-gather export/import plus pin/unpin helpers for shared buffers.

Important symbols/configuration:
- `radeon_gem_prime_get_sg_table()`: exports TTM pages as an `sg_table`.
- `radeon_gem_prime_import_sg_table()`: wraps an imported dma-buf SG list in a Radeon BO using `RADEON_GEM_DOMAIN_GTT`.
- `radeon_gem_prime_pin()` / `radeon_gem_prime_unpin()`: pin shared BOs into GTT and maintain `prime_shared_count`.
- `radeon_gem_prime_export()`: refuses export of userptr-backed TTM objects via `radeon_ttm_tt_has_userptr()`.

Dependencies:
- DMA-buf/PRIME APIs, TTM page tables, reservation objects (`dma_resv`), Radeon BO creation/pinning, and the driver’s GEM object list.

Integration role:
- Bridges generic DRM PRIME hooks to Radeon-specific BO lifecycle and memory-placement rules.
- Imported BOs are inserted into `rdev->gem.objects`, making them visible to normal GEM/TTM management.

Risks:
- Sharing state is manually tracked with `prime_shared_count`; mismatched pin/unpin or lifetime bugs would be hard to diagnose.
- Import path always creates GTT-backed BOs from foreign memory, so performance/capability differs from native VRAM allocations.
- Export explicitly blocks userptr-backed memory, which is correct defensively but is a behavior boundary callers must expect.

Study notes:
- The key policy decision is “shared PRIME memory lives in GTT.”
- Compare the import path’s `dma_resv_lock()` usage with broader BO creation flows if studying synchronization.
