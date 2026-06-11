# Research: sources/bpf-next/drivers/staging/fbtft/fb_agm1264k-fl.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_agm1264k-fl.c`
Specialized FBTFT driver for a dual-KS0108 monochrome panel: validates custom GPIO wiring, writes controller-select-prefixed commands, dithers RGB565 framebuffer data to 1bpp using a small diffusion matrix, then writes left/right halves separately. Important symbols are the GPIO aliases (`EPIN`, `RW`, `CS0`, `CS1`), `write_reg8_bus8()`, `write_vmem()`, and the gamma-correction table; it depends on the generic FBTFT core plus GPIO bit-banging. Study notes: `addr_win` is a file-global window cache, grayscale conversion is CPU-heavy, and this driver is much less generic than the MIPI-style controllers around it.
