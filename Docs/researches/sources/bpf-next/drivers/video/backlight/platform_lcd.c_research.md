# Research: sources/bpf-next/drivers/video/backlight/platform_lcd.c

Source group: `group-003476-9a2bde1f6ae6`
Grouped report: `Docs/researches/groups/group-003476-9a2bde1f6ae6_research.md`

## `sources/bpf-next/drivers/video/backlight/platform_lcd.c`
Purpose: generic platform LCD power wrapper that exposes a `struct lcd_device` and forwards power changes to board-supplied callbacks. `platform_lcd_set_power()` translates LCD core power states plus suspend state into a binary on/off `lcd_power` for `pdata->set_power()`.

Important symbols/config: `struct platform_lcd`, `struct plat_lcd_data`, `platform_lcd_ops`, and `platform_lcd_controls_device()` are the main integration points. Probe requires platform data, optionally calls `pdata->probe()`, registers an LCD device named after the platform device, and initializes it to `LCD_POWER_REDUCED`.

Dependencies/risks/study notes: depends on `<video/platform_lcd.h>` platform data and the LCD class, not DT parsing. PM sleep hooks just flip `suspended` and reissue `platform_lcd_set_power()` with the remembered logical state. There is no validation around `pdata->set_power()` semantics, and callback failures cannot be reported because the callback is `void`.
