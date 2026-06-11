# Research: sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.h

Source group: `group-001690-b3676bad382f`
Grouped report: `Docs/researches/groups/group-001690-b3676bad382f_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/i915_mitigations.h`
Purpose: exports the single mitigation query `i915_mitigate_clear_residuals()`. Integration role: consumers ask for a specific mitigation, not raw bitmasks. Study note: this keeps policy parsing private to the `.c` file.
