# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-regs.h

Source group: `group-002164-aaf2b79529fd`
Grouped report: `Docs/researches/groups/group-002164-aaf2b79529fd_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-regs.h`
- Purpose: central register/bitfield definitions for the `ddbridge` MMIO block.
- Important symbols: SPI, GPIO, board control, interrupt, temp monitor, I2C, DMA buffer, CI, and LNB register offsets plus associated bit masks.
- Integration: used throughout core, I2C, MAX, and MCI code; this is the hardware contract layer.
- Study note: the file makes it clear that several unrelated functional blocks share the same BAR and that CI/LNB both sit at `0x400` depending on hardware type.
