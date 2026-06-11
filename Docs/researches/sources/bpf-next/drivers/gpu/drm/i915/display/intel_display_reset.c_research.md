# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.c

Source group: `group-001655-6bd2b6aff79c`
Grouped report: `Docs/researches/groups/group-001655-6bd2b6aff79c_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_reset.c`
- Purpose: coordinates display-side reset preparation and restoration around a GPU/display reset. `intel_display_reset_prepare()` wedges out a stuck modeset if `pending_fb_pin` is set, serializes with `mode_config.mutex`, acquires all modeset locks, duplicates atomic state, and disables all CRTCs.
- Important details: `intel_display_reset_finish()` either re-commits the duplicated state for test-only resets or reinitializes display HW with `intel_pps_unlock_regs_wa()`, `intel_display_driver_init_hw()`, `intel_clock_gating_init()`, `intel_cx0_pll_power_save_wa()`, `intel_hpd_init()`, then resumes from saved state. Risks/study notes: callers must treat a `true` return as “finish must run” even after internal failures; lock lifetime spans the prepare/finish pair; `fetch_and_zero()` is used to consume `modeset_state` exactly once.
