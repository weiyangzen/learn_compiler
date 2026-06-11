# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_regs.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_regs.h`
- Auto-generated MMIO register offsets for the `PCI_NRTR` hardware router attached to PCI.
- Important layout: low offsets cover credit and debug arbitration (`0x100`-`0x330`); `SPLIT_COEF_0..9`, `SPLIT_CFG`, saturation, reset-token, and timeout registers occupy `0x400`-`0x460`; HBW and LBW range programming spans `0x470`-`0x58C`; regulator and scrambling controls end the block at `0x590`-`0x604`.
- Dependency/integration: this file provides addresses only and relies on `pci_nrtr_masks.h` for field decoding. Risks are off-by-one errors in the indexed range tables and the atypical `mmPCI_NRTR_WPLIT_WR_TST_TOLEN` name. Study notes: the repeated `_0.._7` and `_0.._15` sequences imply firmware/driver loops rather than one-off accesses.
