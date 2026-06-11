# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.c

Source group: `group-001666-11c7e6d62aa6`
Grouped report: `Docs/researches/groups/group-001666-11c7e6d62aa6_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_quirks.c`
- Purpose: centralizes PCI-, DMI-, and DPCD-identified quirks for display hardware and panel/sink behavior.
- Important symbols/config: quirk hooks set bitmasks via `intel_set_quirk()` or `intel_set_dpcd_quirk()`; exported initializers are `intel_init_quirks()` and `intel_init_dpcd_quirks()`; notable actions include disabling LVDS SSC, inverting brightness, forcing backlight presence, increasing timing delays, limiting eDP rate, applying fast-wake sync quirks, and disabling eDP Panel Replay.
- Dependencies and integration: relies on PCI IDs, DMI matching, `drm_dp_dpcd_ident`, and logs via DRM; the resulting quirk bits are consumed across the display stack, including PSR logic checking `QUIRK_DISABLE_EDP_PANEL_REPLAY`.
- Risks and study notes: matching is table-driven and can deliberately wildcard device IDs or sink device IDs, so maintenance errors can over-apply quirks; hooks only set flags and log, so behavior changes are indirect and must be traced to consumers.
