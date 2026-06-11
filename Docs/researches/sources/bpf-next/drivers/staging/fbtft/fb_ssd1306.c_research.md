# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1306.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1306.c`
SSD1306 OLED driver for several small geometries, including special address-window handling for `64x48`, page-packed `write_vmem()`, and contrast-driven gamma. It depends on generic FBTFT write support plus GPIO DC control. Study note: the code explicitly calls out a datasheet-out-of-bounds VCOMH setting (`0x40`), which is useful context for hardware bring-up.
