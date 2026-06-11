# Research: sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.h

Source group: `group-001645-a16cea71a28b`
Grouped report: `Docs/researches/groups/group-001645-a16cea71a28b_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/i9xx_display_sr.h`
- Purpose: declarations for legacy display save/restore helpers.
- Important symbols: `i9xx_display_sr_save()` and `i9xx_display_sr_restore()`.
- Dependencies: forward declaration of `struct intel_display`.
- Integration role: thin header used by suspend/resume or display restore code paths.
- Risks: none locally beyond being a narrow API surface for version-specific restore logic.
- Study notes: intentionally simple; the implementation file contains all behavior.
