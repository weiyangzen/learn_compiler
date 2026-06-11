# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.c

Source group: `group-002735-2d5f2504f567`
Grouped report: `Docs/researches/groups/group-002735-2d5f2504f567_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mhi.c`
- Purpose: implements MHI controller setup and lifecycle for PCI ath11k devices, including hardware-specific channel/event-ring layouts, power transitions, and crash callback handling.
- Important symbols/config: per-chip configs `ath11k_mhi_config_qca6390` and `ath11k_mhi_config_qcn9074`; `RDDM_DUMP_SIZE`; `MHI_TIMEOUT_DEFAULT_MS`; status callback cache `mhi_pre_cb` prevents repeated RDDM-triggered reset queuing.
- Dependencies: Linux MHI core, PCI/MSI helpers, DT reserved-memory parsing, ath11k PCI register access (`ath11k_pcic_read32/write32`), core firmware-path helpers, and ath11k workqueues/reset flow.
- Integration role: `ath11k_mhi_register()` allocates/configures the controller, chooses firmware source and chip config, wires runtime/status/register callbacks, and registers with the MHI bus; `start/stop/suspend/resume/coredump` drive firmware transport state transitions used by `pci.c`.
- Risks/study notes: MSI vector ownership depends on `ATH11K_FLAG_MULTI_MSI_VECTORS`; fixed-memory platforms derive IOVA from DT `memory` nodes; crash handling is asynchronous and gated by unregister state. The reset-vector clear helpers and `MHICTRL_RESET_MASK` sequencing matter for recovery correctness.
