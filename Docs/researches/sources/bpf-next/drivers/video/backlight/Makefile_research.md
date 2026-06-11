# Research: sources/bpf-next/drivers/video/backlight/Makefile

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/Makefile`
- Build manifest for LCD/backlight drivers and the backlight core itself.
- Important mapping: `CONFIG_BACKLIGHT_CLASS_DEVICE -> backlight.o` enables the framework; every concrete driver object is gated by its own `CONFIG_BACKLIGHT_*`/`CONFIG_LCD_*` symbol, including newer entries like `apple_dwi_bl.o`, `aw99706.o`, and `arcxcnn_bl.o`.
- Integration/study notes: this file is the quickest way to map Kconfig symbols to object names and to separate generic framework code from chip-specific drivers.
