# Research: sources/bpf-next/drivers/video/fbdev/carminefb_regs.h

Source group: `group-003481-6126cdebb91e`
Grouped report: `Docs/researches/groups/group-003481-6126cdebb91e_research.md`

## `sources/bpf-next/drivers/video/fbdev/carminefb_regs.h`
- Raw register map/bitfield header for the Carmine GPU: block base offsets, display-layer register offsets, control-register offsets, and bit encodings for display, cursor, DRAM controller, and graph engine setup.
- Integration is direct: `carminefb.c` uses these offsets in simple `readl/writel` wrappers without additional abstraction.
- Study note: this header is effectively the hardware ABI for the driver; names are broad and largely undocumented here, so pairing it with the programming sequences in `carminefb.c` is the main way to understand intended usage.
