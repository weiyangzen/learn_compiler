# Research: sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_busy.c

Source group: `group-001671-6527be1a86d5`
Grouped report: `Docs/researches/groups/group-001671-6527be1a86d5_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gem/i915_gem_busy.c`
Purpose: implements `DRM_I915_GEM_BUSY`, translating active reservation fences into the legacy busy bitmask ABI. Important symbols are `__busy_read_flag()`, `__busy_write_id()`, `__busy_set_if_active()`, and `i915_gem_busy_ioctl()`; dependencies are dma-fence/dma-resv iteration plus i915 request/engine metadata. Integration role is user-visible status reporting on top of GEM object reservation state; risks are explicitly documented ABI mismatches with foreign fences and the fact that composite fence handling returns on the first incomplete child, so engine granularity may be conservative for parallel submissions.
