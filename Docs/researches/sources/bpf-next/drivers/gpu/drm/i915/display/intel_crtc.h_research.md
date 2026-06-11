# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.h

Source group: `group-001649-54928522edd0`
Grouped report: `Docs/researches/groups/group-001649-54928522edd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_crtc.h`
- Purpose: declarations for CRTC lifecycle, vblank management, update synchronization, and basic bandwidth helpers.
- Important symbols/configuration: `VBLANK_EVASION_TIME_US` is build-dependent (`CONFIG_PROVE_LOCKING` increases the margin); exposes `intel_pipe_update_start()/end()`, vblank helpers, CRTC lookup, and bandwidth summarizers.
- Dependencies/integration: consumed throughout the display atomic pipeline by encoders, planes, and commit code.
- Risks/study notes: the header makes the vblank-evasion contract explicit, which is important because callers must pair start/end correctly and understand that update timing is a first-class concern in this driver.
