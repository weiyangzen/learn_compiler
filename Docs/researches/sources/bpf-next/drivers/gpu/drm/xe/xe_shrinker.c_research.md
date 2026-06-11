# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_shrinker.c

Source group: `group-001842-241fb08e5ee9`
Grouped report: `Docs/researches/groups/group-001842-241fb08e5ee9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_shrinker.c`
- Purpose: per-device memory shrinker integrating Xe BO shrink/purge policy with Linux reclaim.
- Important symbols: `struct xe_shrinker`, accounting updater `xe_shrinker_mod_pages()`, scan/count callbacks, staged `xe_shrinker_walk()`, runtime-PM helper logic, and `xe_shrinker_create()`.
- Dependencies/integration: walks TTM LRU managers, invokes `xe_bo_shrink()`, consults TTM backup availability, and may wake runtime PM to shrink flat-CCS-backed objects safely.
- Risks: reclaim context is delicate. The code avoids blocking/writeback aggressively, may queue PM wake work instead of synchronously waking, and must not misuse reclaim-unsafe paths.
- Study notes: policy is “purge first, then shrink, then writeback if allowed”.
