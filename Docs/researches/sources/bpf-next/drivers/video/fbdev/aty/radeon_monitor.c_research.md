# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_monitor.c

Source group: `group-003480-45b02620180c`
Grouped report: `Docs/researches/groups/group-003480-45b02620180c_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_monitor.c`
- Purpose: monitor/panel discovery and mode selection for `radeonfb`, using monitor-layout overrides, OF properties, BIOS tables, EDID, and CRT sense probing.
- Important symbols/config:
  - `radeonfb_default_var` is the fallback 640x480 mode seed.
  - `radeon_get_panel_info_BIOS()` parses the BIOS flat-panel table, fills `panel_info`, and optionally uses BIOS PLL dividers.
  - `radeon_probe_screens()` is the main detector: parse BIOS connector info, honor `monitor_layout`, try OF/I2C/LVDS heuristics/CRT sense, handle reversed DAC/TMDS cases, and optionally discard EDID when `ignore_edid` is set.
  - `radeon_check_modes()` builds `info->modelist`, derives panel timing from BIOS/EDID/registers, applies `mode_option`, and ensures the chosen mode is in the modelist.
  - `radeon_match_mode()` is the `check_var` helper that chooses the closest allowed mode, optionally falling back to VESA modes when panel scaling is available.
- Dependencies/integration:
  - Uses DDC buses from `radeon_i2c.c`, state/layout data from `radeonfb.h`, and fbdev EDID/modelist helpers from `../edid.h` and core fb code.
  - Feeds `panel_info`, `mon1_type`, `mon2_type`, and modedb data back into mode setting in `radeon_base.c`.
- Risks:
  - BIOS table walks and connector-table parsing have minimal structural validation.
  - Detection policy is heuristic-heavy and order-dependent; `reversed_DAC`/`reversed_TMDS` mutates interpretation after initial probing.
  - The code quietly falls back to CRT/default modes in many failure cases, which is robust operationally but can hide root causes.
- Study notes:
  - The logic is layered: manual override first, then platform firmware, then DDC, then hardware sense, then default assumptions.
  - `panel_info` is the key handoff object from detection to mode programming.
