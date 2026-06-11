# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_defines.h

Source group: `group-001677-578eb1157e14`
Grouped report: `Docs/researches/groups/group-001677-578eb1157e14_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_gt_defines.h`
- Purpose: tiny GT-wide constant header.
- Important symbols: `I915_MAX_GT 2`.
- Dependencies/integration: bounds GT arrays/iterators in visible code.
- Risks/study notes: this subset only supports at most two GT slots; callers assume fixed compile-time maximum.
