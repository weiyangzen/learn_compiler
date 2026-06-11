# Research: sources/bpf-next/drivers/staging/fbtft/fb_ssd1325.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ssd1325.c`
SSD1325 grayscale OLED driver that converts RGB565 pixels to 4-bit grayscale nibbles, packs two pixels per byte, and uses the gamma interface as a grayscale lookup-table uploader. It depends on FBTFT and a custom `rgb565_to_g16()` helper. Risks/study notes: the grayscale LUT validator allows only small incremental values, and build selection appears to rely on the suspicious Makefile mapping noted earlier.
