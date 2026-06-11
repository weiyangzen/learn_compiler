# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1305.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1305.c`
SSD1305 OLED driver with page-based vertical addressing, framebuffer bit-packing, optional contrast defaulting from panel height, and blank/contrast hooks. It is similar in shape to the SSD1306 driver but includes rotation-aware segment/COM mapping in init and address setup. Study note: comments warn that command bytes must be sent one at a time because DC must stay low throughout.
