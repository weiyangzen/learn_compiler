# Research: sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.h

Source group: `group-002928-d56f44fbeb7c`
Grouped report: `Docs/researches/groups/group-002928-d56f44fbeb7c_research.md`

## `sources/bpf-next/drivers/ntb/hw/intel/ntb_hw_gen4.h`
Gen4/Gen5/Gen6 register/bitfield definitions and light helper logic for newer Intel NTB hardware.

- Declares MMIO/config offsets for translation windows, doorbells, scratchpads, LTR control, link control/status, PPD registers, and slot status.
- Encodes two different topology bit schemes: `GEN4_PPD_*` for ICX-style parts and `SPR_PPD_*` for SPR/GNR/DMR-style parts.
- Defines Gen4 resource geometry matching Gen3 in size but not in register placement: 32 doorbells plus one link bit, 33 MSI-X vectors, 16 scratchpads.
- Contains control-bit definitions used during link enable/disable and LTR setup: `NTB_CTL_E2I_*`, `NTB_CTL_I2E_*`, `NTB_LTR_*`, `GEN4_LINK_CTRL_LINK_DISABLE`, and `GEN4_SLOTSTS_DLLSCS`.
- Exports `gen4_init_dev`, `ndev_ntb4_debugfs_read`, and `intel_ntb4_ops`.
- Inline helpers `pdev_is_ICX` and `pdev_is_SPR` classify Gen4-family devices by PCI revision, which feeds errata selection in `ntb_hw_gen4.c`.
- Risk/study note: the header duplicates the `ndev_ntb4_debugfs_read` declaration; harmless in C but a small cleanliness issue.
