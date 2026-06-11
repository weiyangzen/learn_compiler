# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dsi_dcs_backlight.c`
Implements panel backlight control over standard MIPI DCS commands. The main flow is `dcs_setup_backlight()` choosing precision/max level, `dcs_set_backlight()` pushing brightness to all configured BL ports, and enable/disable helpers toggling `CONTROL_DISPLAY_*` plus CABC power-save state; `intel_dsi_dcs_init_backlight_funcs()` installs these ops only for `INTEL_BACKLIGHT_DSI_DCS`. Risks are weak error handling around DCS reads/writes and per-port side effects via temporary `mode_flags` mutation.
