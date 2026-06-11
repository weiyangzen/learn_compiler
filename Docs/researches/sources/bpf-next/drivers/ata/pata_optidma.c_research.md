# Research: sources/bpf-next/drivers/ata/pata_optidma.c

Source group: `group-001048-b03facb71f68`
Grouped report: `Docs/researches/groups/group-001048-b03facb71f68_research.md`

## `sources/bpf-next/drivers/ata/pata_optidma.c`
Opti FireStar/FireStar Plus PCI driver adding MWDMA and optional UDMA on top of the older Opti timing model. Key routines are `optidma_mode_setup()`/`optiplus_mode_setup()`, wrapper callbacks for PIO/DMA, `optidma_set_mode()` to finalize PCI register `0x43`, and `optiplus_with_udma()` to detect whether the board wiring actually supports UDMA. It depends on PCI config space, raw port I/O, and libata BMDMA; integration chooses either `optidma_port_ops` or `optiplus_port_ops` at probe time. Notable risks: `optidma_set_mode()` appears to populate both timing nibbles from `link->device[0]` rather than master/slave separately, and `optiplus_with_udma()` prints “UDMA not supported” on the success path as well, which suggests at least one visible logic bug around capability handling.
