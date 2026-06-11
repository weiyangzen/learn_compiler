# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.c

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_driver.c`
- Purpose: high-level display driver lifecycle orchestration: probe, registration, removal, suspend/resume, and display-access gating.
- Important symbols/configuration: staged probe functions `intel_display_driver_early_probe()`, `_probe_noirq()`, `_probe_nogem()`, `_probe()`; registration/removal pairs; access control helpers `intel_display_driver_enable_user_access()`, `disable_...`, `suspend_...`, `resume_...`, `check_access()`; mode config setup in `intel_mode_config_init()`.
- Dependencies: broad integration with BIOS, power domains, CDCLK, CRTC/plane init, DPLL, outputs, hotplug, fbdev, HDCP, PSR, PMDemand, MST, watermark, ACPI, privacy screen, and DRM atomic helpers.
- Integration role: this is the control plane for display bring-up and teardown. It sequences subsystem initialization so lower-level modules can assume prerequisites are satisfied.
- Risks: ordering is the main hazard. Workqueue creation/cleanup, power-domain init, user-access gating, and suspend/resume state duplication must remain matched; failures use many unwind labels, so regressions often show up as leaks or partially initialized subsystems.
- Study notes: read as three timelines: cold probe, unregister/remove, and suspend/resume. The staged naming (`noirq`, `nogem`) mirrors dependency boundaries.
