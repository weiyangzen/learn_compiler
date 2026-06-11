# Research: sources/bpf-next/drivers/video/fbdev/aty/radeon_backlight.c

Source group: `group-003479-5f2b44d5023f`
Grouped report: `Docs/researches/groups/group-003479-5f2b44d5023f_research.md`

## `sources/bpf-next/drivers/video/fbdev/aty/radeon_backlight.c`
- Purpose: Radeon laptop backlight control for `radeonfb`, mainly via LVDS register sequencing and fbdev backlight integration.
- Important symbols/configuration: `struct radeon_bl_privdata` holds `rinfo` plus a polarity quirk flag; `radeon_bl_get_level_brightness()` maps fbdev brightness curve entries into Radeon register levels, optionally inverted; `radeon_bl_update_status()` sequences LVDS enable/disable, brightness modulation, and delayed power transitions via `lvds_timer`; `radeonfb_bl_init()`/`radeonfb_bl_exit()` register and tear down the backlight device.
- Dependencies: uses `radeonfb.h` state such as `mon1_type`, `panel_info.pwr_delay`, `init_state.lvds_gen_cntl`, `pending_lvds_gen_cntl`, mobility/IGP flags, and LVDS/PIXCLK register macros. Integrates with Linux backlight core and optional PowerMac backlight detection.
- Integration role: optional panel-power/backlight layer for Radeon fbdev devices with LCD primary output. It complements but is separate from the acceleration path.
- Risks: LVDS power sequencing is timing-sensitive and hardware-family sensitive; brightness polarity is partly hard-coded by family/model quirks; the code explicitly toggles full panel power, not just PWM level, so mistakes can blank or fail to wake the panel.
- Study notes: treat `radeon_bl_update_status()` as the main state machine. The distinction between “brightness change while panel on” and “panel power up/down sequence with delayed timer completion” is the critical behavior.
