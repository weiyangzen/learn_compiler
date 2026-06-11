# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_clflush.h

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_clflush.h`
Purpose: tiny public API for object clflush. Important symbols are `i915_gem_clflush_object()` plus flags `I915_CLFLUSH_FORCE` and `I915_CLFLUSH_SYNC`. Integration role is straightforward call-site access; there is little standalone risk beyond callers choosing the wrong flags.
