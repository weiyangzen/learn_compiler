# Research: sources/bpf-next/drivers/video/fbdev/via/lcd.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/lcd.c`
Purpose: LCD/LVDS control path: panel identification, LVDS transmitter detection, scaling setup, LCD mode programming, output-path selection, power sequencing, and mobile-state BIOS probing. Important symbols: panel ID mapping in `fp_id_to_vindex()`, transmitter discovery in `viafb_lvds_trasmitter_identify()`, scaling in `load_lcd_scaling()`, main mode-set path `viafb_lcd_set_mode()`, enable/disable helpers for integrated LVDS and VT1636, and BIOS probe `viafb_lcd_get_mobile_state()`. Dependencies/integration: uses register constants/macros from `hw.h`/`share.h`, modes from `viamode.c`, timing writers from `via_modesetting.c`, I2C helpers from `via_i2c.c`, and VT1636 helpers from `vt1636.c`; it is the LCD-specific half of full modesetting. Risks/study notes: highly stateful global access through `viaparinfo`; many chip/layout branches are hard-coded; BIOS parsing uses fixed offsets into mapped ROM and can only report what firmware layout matches this parser.
