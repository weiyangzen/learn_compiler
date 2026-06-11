# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/pci.h`
- Purpose: PCI transport definitions for register offsets, MSI/user-vector structures, transport ops, per-device PCI state, and exported PCI/HIF helpers.
- Important symbols/config: reset and wake register constants, QRTR node-ID helpers, PCI window-region bounds, `struct ath12k_msi_config`, `enum ath12k_pci_flags`, `struct ath12k_pci`, and `struct ath12k_pci_driver`.
- Dependencies/integration/risk notes: depends on Linux PCI/MHI plus `core.h`; this header defines most of the shared transport state consumed by `pci.c`, `mhi.c`, and family-specific PCI drivers. Study `struct ath12k_pci` carefully because fields like `mhi_state`, `register_window`, `flags`, `qmi_instance`, and `window_reg_addr` drive many cross-file behaviors.
