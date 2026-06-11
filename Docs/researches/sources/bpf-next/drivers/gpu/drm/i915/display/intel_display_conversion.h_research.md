# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_conversion.h`
- Purpose: declares the transitional DRM-to-display helper.
- Important symbols/configuration: `struct intel_display *__drm_to_display(struct drm_device *drm);`; header comment says this is conversion-only, not a permanent general API.
- Dependencies: only forward declarations.
- Integration role: keeps the conversion helper isolated so display code can include a minimal header.
- Risks: naming with leading `__` and “transitional” comment signals churn; callers should expect this interface to disappear once struct conversion work completes.
- Study notes: pair with `intel_display_conversion.c`; there is no extra policy here beyond the declaration boundary.
