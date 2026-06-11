# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9341.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9341.c`
ILI9341 driver with 9-bit-SPI-aware context, explicit startup script, `TXBUFLEN`, and two 15-entry gamma tables written to `0xE0/0xE1`. It uses `FBTFT_REGISTER_SPI_DRIVER`, so it binds through SPI vendor/device naming rather than only generic platform aliases. Study notes: the orientation logic uses the classic `MEM_X/Y/V/L/H` bitfields, matching many other MIPI-like panels in this tree.
