# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.h

Source group: `group-002741-0b2189fef0fb`
Grouped report: `Docs/researches/groups/group-002741-0b2189fef0fb_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mhi.h`
- Purpose: small header exposing MHI register offsets, the ath12k-specific MHI state enum, and the exported MHI control functions.
- Important symbols/config: PCIe vector DB/status register offsets, `MHISTATUS`/`MHICTRL`, `MHICTRL_RESET_MASK`, and `enum ath12k_mhi_state`.
- Dependencies/integration/risk notes: included by PCI-side code; values here are hardware-facing and effectively part of the device programming contract. Note that `ATH12K_MHI_RDDM` exists in the enum but is not handled in `mhi.c`, so readers should treat it as reserved/unused unless another file consumes it.
