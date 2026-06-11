# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.c

Source group: `group-001664-929da7cfa910`
Grouped report: `Docs/researches/groups/group-001664-929da7cfa910_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.c`
- Purpose: panel fixed-mode management, DRRS/VRR-aware mode selection, EDID/VBT fixed-mode ingestion, panel follower registration, backlight/panel lifecycle, and connector-side panel detect/prepare hooks.
- Important symbols: `intel_panel_fixed_mode()`, `intel_panel_compute_config()`, `intel_panel_add_edid_fixed_modes()`, `intel_panel_add_vbt_*_fixed_mode()`, `intel_panel_register()`, `intel_panel_prepare()/unprepare()`.
- Dependencies: DRM mode lists and EDID, backlight subsystem, VBT panel data, DRRS/VRR helpers, connector `kdev`/fwnode, DRM panel follower API.
- Integration role: encapsulates all “fixed internal panel” policy. It chooses which panel mode to advertise/use, constrains requested modes to fixed timings, and bridges i915 connectors to generic DRM panel followers after late registration.
- Risks: mode selection has policy quirks around VRR and alternate DRRS modes; panel follower registration is deferred because `kdev` is unavailable earlier; state sync for already-enabled inherited panels is best-effort and intentionally late.
- Study notes: fixed modes live on `connector->panel.fixed_modes`; compute path copies a chosen fixed mode into `adjusted_mode`, optionally modifying `vtotal` for VRR instead of changing the selected mode itself.
