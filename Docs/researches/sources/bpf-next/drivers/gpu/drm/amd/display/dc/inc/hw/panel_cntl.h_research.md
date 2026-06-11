# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/panel_cntl.h

Source group: `group-001432-42b8d0a2f757`
Grouped report: `Docs/researches/groups/group-001432-42b8d0a2f757_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/inc/hw/panel_cntl.h`
- Purpose: panel/backlight control abstraction for embedded panels.
- Important symbols: `MAX_BACKLIGHT_LEVEL`, saved register snapshot struct, `panel_cntl_funcs`, init data, and `panel_cntl`.
- Dependencies/integration: depends on `dc_types.h`; link-service eDP flows likely call into implementations of this interface for backlight/power sequencing.
- Risks/study notes: stored register fields imply suspend/resume or init replay sensitivity; backlight API uses fixed-point-like `backlight_pwm_u16_16`, so scale interpretation matters.
