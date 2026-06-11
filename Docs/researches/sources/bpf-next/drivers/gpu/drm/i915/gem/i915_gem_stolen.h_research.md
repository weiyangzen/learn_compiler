# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_stolen.h

Source group: `group-001673-a5e71f4b8a5f`
Grouped report: `Docs/researches/groups/group-001673-a5e71f4b8a5f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_stolen.h`
Declares stolen-region setup for system/local variants, stolen-object creation, the stolen-object predicate, and `I915_GEM_STOLEN_BIAS`. It also exports `i915_display_stolen_interface` for display code to reserve/release nodes inside stolen memory. Integration is mostly cross-subsystem plumbing between GEM and display/KMS.
