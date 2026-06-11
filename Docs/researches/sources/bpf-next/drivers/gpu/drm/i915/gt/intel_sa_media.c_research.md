# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sa_media.c

Source group: `group-001679-75639331b571`
Grouped report: `Docs/researches/groups/group-001679-75639331b571_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_sa_media.c`
- Purpose: early setup for a standalone media GT object that reuses primary GT MMIO mapping.
- Important symbols: `intel_sa_mediagt_setup()`.
- Behavior: allocates a fresh `intel_uncore`, sets `gsi_offset`, shares the primary GT `irq_lock`, runs `intel_gt_common_init_early()` and `intel_uncore_init_early()`, reuses `i915->uncore` register mapping, stores `phys_addr`, and caches the resulting media GT in `i915->media_gt`.
- Dependencies: DRM managed allocation, GT common init, uncore init, primary GT lookup via `to_gt(i915)`.
- Integration role: bridges a media-only GT into the existing GT/uncore abstraction without duplicating MMIO mappings.
- Risks/study notes: assumes exactly one media GT and shared general MMIO space; failures are defensive (`drm_WARN_ON`) but recovery is minimal.
