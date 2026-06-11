# Research: sources/bpf-next/drivers/staging/fbtft/fb_hx8357d.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8357d.c`
HX8357D driver using symbolic command names from `fb_hx8357d.h`, with a long panel/gamma/power init sequence and orientation handling through `MIPI_DCS_SET_ADDRESS_MODE`. It depends on FBTFT, MIPI DCS, and the local header for controller-specific opcodes. The code is mostly initialization data; the main behavior to study is the `par->bgr` inversion logic in `set_var()`.
