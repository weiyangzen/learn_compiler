# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.h

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/pci.h`
- Purpose: defines PCI-reset/register constants and the `struct ath11k_pci` private state carried in `ab->drv_priv`.
- Important symbols: reset and power-control register offsets, L1SS/QSERDES tuning macros, `ATH11K_PCI_ASPM_RESTORE`, and fields like `mhi_ctrl`, `mhi_pre_cb`, `register_window`, `window_lock`, `dma_mask`.
- Dependencies: Linux MHI plus `core.h`; register macros rely on `ab->hw_params.regs`.
- Integration role: shared state for `pci.c`, `mhi.c`, and windowed PCI register access in `pcic.c`.
- Risks/study notes: `register_window` caching is concurrency-sensitive and protected by `window_lock`; wrong hw-param register tables would corrupt low-level reset/link tuning.
