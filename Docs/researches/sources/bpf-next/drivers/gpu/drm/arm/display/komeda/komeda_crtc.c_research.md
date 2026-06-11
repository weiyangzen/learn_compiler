# Research: sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_crtc.c

Source group: `group-001610-91f23392ea2e`
Grouped report: `Docs/researches/groups/group-001610-91f23392ea2e_research.md`

## `sources/bpf-next/drivers/gpu/drm/arm/display/komeda/komeda_crtc.c`
- Purpose: DRM CRTC implementation for Komeda: atomic check/enable/disable/flush, mode validation/fixup, clock management, bridge hookup, and event handling.
- Important symbols/configuration: `komeda_crtc_atomic_check`, `komeda_crtc_prepare/unprepare`, `komeda_crtc_handle_event`, `komeda_crtc_atomic_enable/disable/flush`, `komeda_crtc_mode_valid/fixup`, `komeda_kms_setup_crtcs`, `komeda_kms_add_crtcs`.
- Dependencies/integration: coordinates generic DRM atomic helpers with `komeda_dev_funcs`, pipeline state builders, runtime PM, pixel/aclk clocks, and optional writeback connectors.
- Risks/study notes: disable is intentionally two-phase because some D71 shadow registers do not latch when the display output is already turning off. This file is the main bridge from DRM atomic sequencing to hardware flush semantics.
