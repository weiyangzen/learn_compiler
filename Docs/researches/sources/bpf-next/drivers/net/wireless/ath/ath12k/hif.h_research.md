# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/hif.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/hif.h`
- Purpose: host interface abstraction for bus-specific operations.
- Important symbols:
  - `struct ath12k_hif_ops`: MMIO access, IRQ control, lifecycle (`start/stop/power/suspend/resume`), service-to-pipe mapping, MSI helpers, panic/coredump hooks.
  - inline wrappers: `ath12k_hif_map_service_to_pipe()`, `ath12k_hif_get_user_msi_vector()`, `ath12k_hif_read32()/write32()`, power/IRQ helpers.
- Dependencies: `core.h`.
- Integration role: isolates bus-specific implementations (PCI/AHB etc.) from HTC/HAL/common driver logic.
- Risks: wrappers sometimes silently no-op or return `-EOPNOTSUPP` when an op is absent; callers must handle optional capability patterns correctly.
- Study notes: `hal.c` uses `ath12k_hif_write32()` for non-LMAC SRNG pointer updates, so HIF is part of ring-operation correctness, not just boot transport.
