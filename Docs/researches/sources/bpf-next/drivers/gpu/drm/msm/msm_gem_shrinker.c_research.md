# Research: sources/bpf-next/drivers/gpu/drm/msm/msm_gem_shrinker.c

Source group: `group-001721-b580c0d6f210`
Grouped report: `Docs/researches/groups/group-001721-b580c0d6f210_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/msm_gem_shrinker.c`
- Purpose: DRM/MSM GEM memory reclaim path. It exposes a shrinker for reclaiming purgeable/evictable GEM buffers and a separate vmap purge notifier for dropping CPU mappings.
- Important symbols: `enable_eviction` module param gates swap-backed eviction; `can_swap()` and `can_block()` decide reclaim aggressiveness; `with_vm_locks()` acquires all VM reservation locks associated with an object before `msm_gem_purge()` / `msm_gem_evict()`.
- Reclaim stages in `msm_gem_shrinker_scan()` progress from cheap to expensive: purge `dontneed`, evict `willneed` when swap exists, then optionally wait for idle and retry active objects. `trace_msm_gem_shrink()` records per-stage results.
- `msm_gem_shrinker_vmap()` walks LRU lists (`dontneed`, `willneed`, `pinned`) and calls `msm_gem_vunmap()` up to `vmap_shrink_limit`.
- Dependencies/integration: tied to `msm_drm_private->lru`, DRM GEM LRU helpers, GPUVM reservation objects, and tracepoints.
- Risks/study notes: reclaim skips objects on reservation-lock contention rather than retrying; `wait_for_idle()` only waits briefly; comment says eviction is “default disabled” but `enable_eviction` is initialized `true`, so the comment appears stale.
