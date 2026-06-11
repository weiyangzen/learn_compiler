# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.h`
- Purpose: small MHI interface header exposing ath11k MHI lifecycle APIs and the PCI/MHI register offsets used during reset/vector clearing.
- Important symbols: `PCIE_TXVECDB`, `PCIE_TXVECSTATUS`, `PCIE_RXVECDB`, `PCIE_RXVECSTATUS`, `MHISTATUS`, `MHICTRL`, `MHICTRL_RESET_MASK`.
- Dependencies: includes `pci.h` so callers can pass `struct ath11k_pci` / `struct ath11k_base`.
- Integration role: consumed mainly by PCI bring-up/reset code; `ath11k_mhi_clear_vector()` and `ath11k_mhi_set_mhictrl_reset()` are part of the low-level reset path in `pci.c`.
- Risks/study notes: register constants here are hardware-facing and must stay aligned with the SoC PCIe/MHI block; mismatches would break reset and recovery before higher layers initialize.
