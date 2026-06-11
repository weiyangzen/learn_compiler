# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1351.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1351.c`
SSD1351 OLED driver that can optionally register an onboard backlight device, runs a fixed init sequence, maps rotation into remap-register bits, and exposes another cumulative 63-entry grayscale gamma table. Dependencies include backlight core, SPI, and `string_choices.h` for debug logging. Integration note: backlight control is only installed when `pdata->display.backlight == FBTFT_ONBOARD_BACKLIGHT`.
