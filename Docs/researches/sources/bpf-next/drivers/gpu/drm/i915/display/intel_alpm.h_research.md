# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_alpm.h

Source group: `group-001646-258903585231`
Grouped report: `Docs/researches/groups/group-001646-258903585231_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_alpm.h`
- Purpose: public ALPM/LOBF API surface.
- Important symbols: init, compute, configure, sink enable/disable/error handling, debugfs hookup, and helper queries around AUX/AUX-less capability and mode.
- Dependencies/config: forward-declares only DP/crtc/connector state types.
- Integration role: used by DP/eDP pipeline code to keep ALPM logic isolated from the main DP driver.
- Risks: none in the header; semantics depend on display-version and PSR/VRR state in the implementation.
- Study notes: the header usefully reveals the ALPM lifecycle: init -> compute -> configure port/source/sink -> runtime disable/error checks.
