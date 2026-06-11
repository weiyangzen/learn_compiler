# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.c

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.c`
- Purpose: reusable pool of GEM objects used as temporary/shadow GT buffers, with aging and asynchronous reclamation.
- Important symbols: `bucket_for_size()`, `intel_gt_get_buffer_pool()`, `intel_gt_buffer_pool_mark_used()`, `pool_retire()`, `pool_free_older_than()`, `intel_gt_flush_buffer_pool()`. Pool buckets are power-of-two-ish, capped into four lists.
- Dependencies/integration: relies on `i915_active` for lifetime/retirement, GEM object pin/unpin and shrinker visibility, GT unordered workqueue, and RCU-protected list reuse.
- Risks/study notes: nodes transition through active/inactive via `age == 0`; reclamation is opportunistic with `spin_trylock_irq`; callers must call `mark_used()` before `mark_active()` or `GEM_WARN_ON` fires; stale nodes can persist up to ~1s unless explicitly flushed.
