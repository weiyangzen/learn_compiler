# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1331.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1331.c`
SSD1331 OLED driver with command/data split writes via `write_reg8_bus8()`, grayscale LUT programming through a 63-entry accumulated gamma curve, and simple window/blank hooks. It is a standard FBTFT binding with `96x64` geometry. Study point: the gamma validator is cumulative and enforces the controller’s “sum <= 180” constraint rather than masking fields.
