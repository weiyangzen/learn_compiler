# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_memcpy.h`
Purpose: declares accelerated WC copy APIs and exposes convenience macros for capability/precondition testing. Important symbols: `i915_can_memcpy_from_wc()` and `i915_has_memcpy_from_wc()` abuse the zero-length call contract for cheap checks. Integration role: lets hot paths branch before attempting expensive fallback logic. Study note: the macros only validate low alignment bits/capability, not actual mapping safety.
