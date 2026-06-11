# Research: sources/bpf-next/drivers/net/can/sja1000/plx_pci.c

Source group: `group-002358-b5c202b6a183`
Grouped report: `Docs/researches/groups/group-002358-b5c202b6a183_research.md`

## `sources/bpf-next/drivers/net/can/sja1000/plx_pci.c`
Purpose: Generic PLX90xx/PEX8311 bridge-based PCI driver covering many vendor-specific SJA1000 boards through data-driven BAR/channel/reset mappings.

Important symbols/configuration:
- `struct plx_pci_card_info` is the key abstraction: board name, channel count, CAN clock/OCR/CDR, config BAR mapping, per-channel BAR/offset/size mappings, and reset callback.
- Many static card descriptors cover Adlink, esd, IXXAT, Marathon, TEWS, CTI, Elcus, MOXA, and ASEM boards.
- Reset helpers differ for PLX9030/9050/9052, PLX9056/PEX8311, Marathon variants, and ASEM raw board.
- `plx_pci_check_sja1000()` validates both BasicCAN reset state and PeliCAN transition state.

Dependencies:
- PCI core, SJA1000 core, MMIO.

Integration role:
- PCI ID table binds each board to a `plx_pci_card_info`.
- `plx_pci_add_card()` maps shared config space, performs board-specific reset, maps each channel BAR, probes/registers channels, then enables bridge interrupt routing.

Risks:
- Highly table-driven; incorrect BAR/offset metadata is fatal and may be hard to diagnose.
- Cleanup unmaps `priv->reg_base` directly even though it may include an added offset into an iomap result; this assumes `pci_iomap()` return and stored pointer are equivalent for unmapping, which is fragile.
- Several reset paths remap BARs transiently and depend on board-specific timing.

Study notes:
- The descriptor tables are the real heart of this file; the procedural code is mostly generic around them.
