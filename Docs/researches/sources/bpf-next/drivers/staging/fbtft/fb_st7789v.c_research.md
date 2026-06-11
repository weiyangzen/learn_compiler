# Research: sources/bpf-next/drivers/staging/fbtft/fb_st7789v.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_st7789v.c`
More advanced ST7789V driver with optional tearing-effect GPIO/IRQ synchronization, panel-specific init choices (`HSD20_IPS`), transport selection based on bus width, and masked gamma programming for positive/negative curves. It depends on completions, IRQs, GPIO descriptors, MIPI DCS, and generic FBTFT write helpers. Key risks/study points are TE-timeout handling, the compile-time `HSD20_IPS` specialization, and the fact that unsupported bus widths only log and return `0` in `write_vmem()`.
