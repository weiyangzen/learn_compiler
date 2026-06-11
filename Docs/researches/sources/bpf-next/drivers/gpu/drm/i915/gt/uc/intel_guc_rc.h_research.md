# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.h

Source group: `group-001683-5c89e45ccb69`
Grouped report: `Docs/researches/groups/group-001683-5c89e45ccb69_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/uc/intel_guc_rc.h`
- Purpose: inline policy helpers and RC control declarations.
- Important symbols: `intel_guc_rc_is_supported/wanted/used` plus enable/disable prototypes.
- Integration/study notes: “used” is stricter than “supported”, requiring GuC submission to be active as well.
