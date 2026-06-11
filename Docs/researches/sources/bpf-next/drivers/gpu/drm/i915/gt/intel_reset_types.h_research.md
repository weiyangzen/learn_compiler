# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset_types.h

Source group: `group-001678-492862c51407`
Grouped report: `Docs/researches/groups/group-001678-492862c51407_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/intel_reset_types.h`
- Purpose: defines persistent reset state and flag layout.
- Important symbols/configuration: `struct intel_reset` with `flags`, `mutex`, `queue`, and `backoff_srcu`; flag definitions `I915_RESET_BACKOFF`, `I915_RESET_ENGINE`, `I915_WEDGED_ON_INIT`, `I915_WEDGED_ON_FINI`, `I915_WEDGED`.
- Dependencies/integration: embedded in GT state and used by reset, wedging, and submission backoff paths.
- Risks/study notes: flag bit placement is deliberate, especially engine-reset bits growing upward and wedge bits occupying top bits of `unsigned long`.
