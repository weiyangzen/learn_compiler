# Research: sources/bpf-next/drivers/firewire/nosy.h

Source group: `group-001287-e7736d8ae2f3`
Grouped report: `Docs/researches/groups/group-001287-e7736d8ae2f3_research.md`

## `sources/bpf-next/drivers/firewire/nosy.h`
- Purpose: hardware register and DMA/PCL definitions for the TI PCILynx chipset used by `nosy.c`.
- Important symbols/config: MMIO offsets like `PCI_INT_STATUS`, `LINK_CONTROL`, `LINK_PHY`, `FIFO_SIZES`; DMA/PCL encodings like `PCL_CMD_RCV`, `PCL_LAST_BUFF`, `DMA_CHAN_CTRL_ENABLE`, and interrupt bits like `PCI_INT_DMA0_HLT`.
- Dependencies: none beyond preprocessor use; it is a pure constants header.
- Integration role: acts as the chip-specific contract that lets `nosy.c` build DMA programs, enable snoop mode, service interrupts, and touch PHY/link state.
- Risks/study notes: this is a raw hardware map with many magic values and no type/range checking; understanding `nosy.c` requires reading this header side by side with the PCILynx specification.
