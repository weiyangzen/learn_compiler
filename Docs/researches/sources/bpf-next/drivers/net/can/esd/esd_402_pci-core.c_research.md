# Research: sources/bpf-next/drivers/net/can/esd/esd_402_pci-core.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/esd/esd_402_pci-core.c`
PCIe card wrapper for the esd 402 family using an esdACC FPGA core. It handles PCI enablement, BAR mapping, FPGA overview initialization, coherent DMA buffer allocation/configuration, MSI setup, shared IRQ registration, per-core candev creation, and teardown. Important symbols are `struct pci402_card`, the two bittiming-const variants, `pci402_init_card()`, `pci402_init_dma()`, `pci402_init_interrupt()`, and `pci402_init_cores()`, which connect the board wrapper to `esdacc.c` callbacks and the CAN mid-layer. Risks/study notes: the code warns that CAN-FD-capable esdACC hardware is detected but “not supported yet” even though it selects FD-style bittiming constants, so feature exposure versus actual protocol support needs careful reading.
