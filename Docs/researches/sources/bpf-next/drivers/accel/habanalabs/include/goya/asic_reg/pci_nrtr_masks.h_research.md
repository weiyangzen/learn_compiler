# Research: sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_masks.h

Source group: `group-001010-e0392abb0b4a`
Grouped report: `Docs/researches/groups/group-001010-e0392abb0b4a_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/include/goya/asic_reg/pci_nrtr_masks.h`
- Auto-generated bitfield map for the Goya `PCI_NRTR` block. It defines shifts/masks for PCI router credit control, arbitration debug state, split/ordering policy, address-range filters, regulator results, and scrambling enable bits.
- Important groups: `PCI_NRTR_HBW_MAX_CRED_*` and `PCI_NRTR_LBW_MAX_CRED_*` size request/response credits; `PCI_NRTR_DBG_*_ARB*` expose per-direction arbitration state and max credit; `PCI_NRTR_SPLIT_*` configures read/write throttling, timeout, ordering, and mesh selection; `*_RANGE_*` encode HBW/LBW hit, mask, and base fields; `PCI_NRTR_RGLTR_*` and `*_SCRAMB_*` control ancillary features.
- Dependency/integration: meant to pair with `pci_nrtr_regs.h`, where code writes the register offsets and uses these masks to pack/unpack fields. Risk is high because several fields are repeated with similar names and widths, and one symbol family is spelled `WPLIT` rather than `SPLIT`, so consumers must match names exactly. Study by mapping each mask group to its register name and noting the common 6-bit credit / 16-bit saturation / 32-bit timeout patterns.
