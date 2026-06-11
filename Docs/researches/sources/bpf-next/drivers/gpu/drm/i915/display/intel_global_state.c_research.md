# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.c`
Generic atomic-global-state framework for display-wide objects that are not per-CRTC/plane. Important symbols: `intel_global_obj`, `intel_global_state`, internal `intel_global_commit`, state duplication/acquire/swap/clear helpers, serialization, dependency waiting, and commit completion signaling. Dependencies/integration: layered on top of `intel_atomic_state`, krefs, completions, and modeset locks; risks are subtle lifetime/ownership transitions, requirement to hold or acquire all CRTC locks for write serialization, and 10-second dependency timeouts.
