# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.h

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_global_state.h`
Type and API declarations for the atomic global-state subsystem. Important configuration: object vtable (`atomic_duplicate_state`/`atomic_destroy_state`), state flags (`changed`, `serialized`), and the public swap/lock/commit functions. Integration role: intended for shared display resources needing atomic commit ordering beyond per-CRTC state.
