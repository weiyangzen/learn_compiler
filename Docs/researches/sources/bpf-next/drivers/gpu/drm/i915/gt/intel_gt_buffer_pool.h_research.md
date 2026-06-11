# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_buffer_pool.h`
- Purpose: small public API for borrowing, marking active, and releasing pooled GT buffers.
- Important symbols: `intel_gt_get_buffer_pool()`, `intel_gt_buffer_pool_mark_used()`, inline `intel_gt_buffer_pool_mark_active()`, inline `intel_gt_buffer_pool_put()`.
- Dependencies/integration: wraps `i915_active_add_request()` / `i915_active_release()` so request retirement drives object return to pool.
- Risks/study notes: API assumes object ownership/locking discipline from GEM layer; `mark_active()` implicitly depends on prior `mark_used()` pinning.
