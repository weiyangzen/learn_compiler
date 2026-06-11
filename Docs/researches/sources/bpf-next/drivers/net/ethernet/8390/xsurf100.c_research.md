# Research: sources/bpf-next/drivers/net/ethernet/8390/xsurf100.c

Source group: `group-002380-da7b47af8ae8`
Grouped report: `Docs/researches/groups/group-002380-da7b47af8ae8_research.md`

## `sources/bpf-next/drivers/net/ethernet/8390/xsurf100.c`
- Purpose: glue driver for the Amiga Zorro X-Surf 100 card, adapting its FPGA register/data windows to the generic `ax88796` platform driver.
- Important symbols/config: X-Surf address constants (`XS100_IRQSTATUS_BASE`, `XS100_8390_BASE`, `XS100_8390_DATA32_*`), platform data wrapper `struct xsurf100_ax_plat_data`, 32-bit data movers `z_memcpy_fromio32()`, `z_memcpy_toio32()`, and custom block I/O hooks `xs100_block_input/output()`.
- Dependencies: Zorro bus, platform device APIs, Amiga IRQ constants, Zorro MMIO helpers, and `net/ax88796.h`. It also pulls in `8390.h` to reuse NE-style register naming.
- Integration role: `xsurf100_probe()` reserves control/data windows, maps them, fills `ax_plat_data`, overrides block I/O for fast 32-bit transfers, then registers a child platform device named `"ax88796"` with resources and platform data.
- Risks: probe passes stack-assembled platform data to `platform_device_register_resndata()`, so correctness depends on that API copying the payload. Tail byte/word handling mixes 32-bit bulk paths with 16/8-bit port accesses. IRQ qualification is FPGA-specific.
- Study notes: this is mostly an adapter layer; the real MAC logic is delegated to the AX88796 driver, while this file optimizes the transport path and resource plumbing.
