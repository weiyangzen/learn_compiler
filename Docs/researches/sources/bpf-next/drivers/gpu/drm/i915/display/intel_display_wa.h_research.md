# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.h

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_wa.h`
- Purpose: declares the workaround API, the WA enum, and the `intel_display_wa()` wrapper that stringifies the requested WA for diagnostics.
- Important details: the header also provides an `I915`-specific inline stub for `intel_display_needs_wa_16023588340()` so i915 builds can compile without an out-of-line implementation. Risks/study notes: the comment explicitly states that every enum entry must have a corresponding `__intel_display_wa()` case.
