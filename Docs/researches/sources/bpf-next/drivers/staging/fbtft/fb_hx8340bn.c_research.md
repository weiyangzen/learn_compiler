# Research: sources/bpf-next/drivers/staging/fbtft/fb_hx8340bn.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8340bn.c`
Himax HX8340BN driver using 8-bit command registers, optional 9-bit SPI emulation context, MIPI DCS pixel/address mode commands, and programmable gamma curves. Important configuration includes `TXBUFLEN`, `DEFAULT_GAMMA`, and the `emulate` module parameter; dependencies are FBTFT plus `mipi_display.h`. Study notes: only gamma curve `GC0` is customized when curve selector is zero, so `set_gamma()` is partly a mode selector rather than pure LUT programming.
