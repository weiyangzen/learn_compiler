# Research: sources/bpf-next/drivers/staging/fbtft/fbtft-bus.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fbtft-bus.c`
Core FBTFT transport helpers: macro-generated `write_reg` implementations for 8/16-bit buses, 9-bit SPI register writes, and generic framebuffer write helpers for 16bpp over 8/9/16-bit transports. Important symbols are `define_fbtft_write_reg(...)`, `fbtft_write_vmem16_bus8()`, `fbtft_write_vmem16_bus9()`, and `fbtft_write_vmem16_bus16()`. Study notes: this file is the common ABI layer many controller drivers rely on, and behavior around `par->startbyte`, endian conversion, and 9-bit emulation padding is central to understanding controller-specific code above.
