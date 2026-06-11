# Research: sources/bpf-next/drivers/video/fbdev/omap/lcd_palmte.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap/lcd_palmte.c`
Purpose: minimal board-specific panel description for Palm Tungsten E.

Important symbols/configuration: `palmte_panel` provides fixed TFT geometry, polarities, and timing numbers; probe only calls `omapfb_register_panel()`.

Dependencies/integration role: no private runtime state, no GPIO/backlight hooks; relies entirely on omapfb core and board platform device naming (`lcd_palmte`).

Risks: all timings and signal flags are hard-coded; no disable/remove logic beyond module framework defaults.

Study notes: useful baseline for what the omapfb core requires from the simplest possible panel.
