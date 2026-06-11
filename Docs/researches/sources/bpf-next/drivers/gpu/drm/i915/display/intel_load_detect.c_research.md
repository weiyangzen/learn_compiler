# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_load_detect.c

Source group: `group-001663-1b37d7438444`
Grouped report: `Docs/researches/groups/group-001663-1b37d7438444_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_load_detect.c`
Purpose: temporary load-detect modeset support for probing connectors that need an active pipe. Important symbols: `intel_load_detect_get_pipe()` finds or borrows a compatible CRTC, builds an internal atomic state with a hardcoded 640x480@72 mode, disables planes via `intel_modeset_disable_planes()`, commits it, and returns a duplicated restore state; `intel_load_detect_release_pipe()` restores old state. Dependencies: DRM atomic modeset helpers, connector-to-encoder lookup, CRTC locking via acquire ctx, and vblank wait. Integration role: utility for detect paths that need live scanout, historically relevant to analog-style probing. Risks/study notes: this function mutates live modeset state and can fail with `-EDEADLK`; restore-state creation is explicit and partial; connector mutex must already be held.
