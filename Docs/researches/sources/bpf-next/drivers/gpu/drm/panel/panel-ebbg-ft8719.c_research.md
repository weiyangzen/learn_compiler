# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-ebbg-ft8719.c

Source group: `group-001759-6a06f5016eec`
Grouped report: `Docs/researches/groups/group-001759-6a06f5016eec_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-ebbg-ft8719.c`
- Purpose: generated DRM MIPI-DSI panel driver for one EBBG FT8719 video-mode panel with minimal DCS init and fixed mode.
- Important symbols/config: `regulator_names[]` / `regulator_enable_loads[]` define three rails (`vddio`, `vddpos`, `vddneg`) and their load requirements; `ebbg_ft8719_reset()` encodes the reset pulse train; `ebbg_ft8719_on()/off()` use `mipi_dsi_multi_context` to batch brightness, control-display, power-save, sleep, and display on/off commands.
- Dependencies/integration: uses regulator bulk APIs, reset GPIO, `drm_panel_of_backlight()`, fixed `1080x2246@60` timing, and a 4-lane RGB888 video-burst non-continuous DSI link.
- Risks: `unprepare()` ignores the return from `ebbg_ft8719_off()`, so shutdown DCS failures do not change the return path; the init is intentionally tiny, so success depends on panel defaults matching the hardcoded brightness/control settings.
- Study notes: this file is a good example of the modern small-panel pattern: regulator bulk enable, reset pulse, compact DCS bring-up, fixed mode advertisement, and clean attach/detach handling.
