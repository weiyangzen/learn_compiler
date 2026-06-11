# Research: sources/bpf-next/drivers/video/backlight/jornada720_lcd.c

Source group: `group-003475-2c011be703dd`
Grouped report: `Docs/researches/groups/group-003475-2c011be703dd_research.md`

## `sources/bpf-next/drivers/video/backlight/jornada720_lcd.c`
LCD power/contrast companion driver for HP Jornada 700-series using the same MCU SSP channel and PPC GPIO. Important logic includes `jornada_lcd_get/set_contrast()`, `jornada_lcd_get/set_power()`, and default initialization in probe. Dependencies are `lcd_device`, Jornada SSP helpers, PPC_LDD2 GPIO bit control, and the framebuffer device name constant `S1D_DEVICENAME`. Study note: contrast transactions only happen when power is on, and power control is a direct GPIO toggle with no richer panel state machine.
