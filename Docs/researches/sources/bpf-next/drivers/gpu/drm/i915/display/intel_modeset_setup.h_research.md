# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.h

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.h`
- Purpose: public declaration for hardware-state setup entrypoint.
- Important symbols: `intel_modeset_setup_hw_state(struct intel_display *, struct drm_modeset_acquire_ctx *)`.
- Dependencies: only forward declarations for `intel_display` and DRM modeset acquire context.
- Integration role: lets higher-level display init call the readout/sanitize pipeline without exposing internal helpers.
- Risks/study notes: minimal header; implementation complexity is entirely in the `.c` file.
