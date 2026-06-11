# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_core.h

Source group: `group-001653-4f6df4e31c63`
Grouped report: `Docs/researches/groups/group-001653-4f6df4e31c63_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_display_core.h`
- Purpose: central definition of `struct intel_display` and major display-owned substructures.
- Important symbols/configuration: function tables `intel_display_funcs` and `intel_wm_funcs`; subsystem state holders such as `intel_audio`, `intel_dpll_global`, `intel_frontbuffer_tracking`, `intel_hotplug`, `intel_vbt_data`, `intel_wm`; large `struct intel_display` aggregating runtime state, locks, workqueues, global state objects, power, IRQ, backlight, HDCP, GMBUS, FBC, restore state, etc.
- Dependencies: Linux locking/workqueue/list primitives; DRM connector/modeset types; many internal display headers (`intel_cdclk.h`, `intel_display_device.h`, `intel_display_power.h`, `intel_dpll_mgr.h`, `intel_fbc.h`, `intel_gmbus.h`, `intel_wm_types.h`, etc.).
- Integration role: this is the in-memory backbone of the display driver. Almost every other file here reads or mutates fields in this struct, and the nested grouping documents subsystem ownership boundaries.
- Risks: very high coupling and lifetime complexity; correctness depends on following lock comments (`wm_mutex`, `irq.lock`, `gmbus.mutex`, `hdcp_mutex`, etc.); fields like cached IMRs and shadow registers must stay synchronized with HW.
- Study notes: study the nested groups, not just field names. The comments often explain the hardware or locking invariant more clearly than the type alone.
