# Research: sources/bpf-next/drivers/video/backlight/corgi_lcd.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/corgi_lcd.c`
Combined SPI LCD + backlight driver for Sharp Zaurus handhelds, with explicit LCD power sequencing and a separate raw backlight intensity path. Important pieces are `struct corgi_lcd`, pseudo-I2C helpers over SSP (`lcdtg_*`), `corgi_lcd_power_on/off()`, mode switching via `corgi_lcd_set_mode()`, and battery/suspend gating through global `corgibl_flags`. Dependencies include SPI, GPIO descriptors, `lcd_device`, `backlight_device`, platform data (`struct corgi_lcd_platform_data`), and board-global `sharpsl_param`. Risks/study notes: global singleton state (`the_corgi_lcd`, `corgibl_flags`) assumes one device, error returns from many `corgi_ssp_lcdtg_send()` calls are ignored, and initialization is timing/order sensitive.
