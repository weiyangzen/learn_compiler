# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.h

Source group: `group-001648-331e94aa6205`
Grouped report: `Docs/researches/groups/group-001648-331e94aa6205_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_cmtg.h`
- Purpose: minimal public declaration for CMTG sanitization.
- Important symbols: `intel_cmtg_sanitize(struct intel_display *display)`.
- Integration role: intended for display init/sanitize flow; no runtime state or atomic API is exposed here.
- Study notes: the tiny surface area matches the implementation’s current “sanitize only” scope.
