# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.c

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.c`
Implements TTM move/migration for i915, including GPU blit acceleration and memcpy fallback. Important symbols are `i915_ttm_move_notify()`, `i915_ttm_adjust_domains_after_move()`, `i915_ttm_adjust_gem_after_move()`, `i915_ttm_accel_move()`, the async fence-backed memcpy fallback worker, `i915_ttm_move()`, and `i915_gem_obj_copy_ttm()`. Dependencies include migrate context/blitter, deps tracking, refcounted SG tables, TTM kmap iterators, reservation fences, and region lookup; integration role is maintaining data consistency when BOs move between system and local memory or are copied for PM backup. Risks: fallback behavior can wedge the GPU and mark objects `unknown_state` when memcpy is disallowed, selftest knobs deliberately perturb failure paths, and move correctness depends on both fence/dependency handling and cache-level selection.
