# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_rx.c`
- Purpose: Wi-Fi 7 receive datapath implementation, covering normal RX, REO command handling, fragment reassembly/reinjection, error-ring/WBM error handling, monitor-related helpers, and RXDMA ring filter setup.
- Important symbols/config: key entrypoints are `ath12k_wifi7_dp_rx_process()`, `ath12k_wifi7_dp_rx_process_err()`, `ath12k_wifi7_dp_rx_process_wbm_err()`, `ath12k_wifi7_dp_rx_process_reo_status()`, `ath12k_wifi7_dp_rx_assign_reoq()`, and `ath12k_wifi7_dp_reo_cmd_send()`. It also defines REO LUT qref setup/reset, TID queue updates, fragment cleanup/reassembly, null-Q-descriptor handling, and per-chip `ath12k_dp_rxdma_ring_sel_config_*()` helpers.
- Dependencies: generic ath12k RX helpers, HAL desc parsing, peer/TID state, DMA mapping, REO SRNGs, hardware-group multi-device plumbing, mac80211 RX status, timers, and crypto/MIC utilities.
- Integration role: this is the core Wi-Fi 7 RX engine behind the `dp->ops` callbacks. It translates REO destination descriptors into SKBs, performs undecap/crypto bookkeeping, manages REO queue descriptors and commands, and handles exceptional paths that generic code delegates to architecture-specific routines.
- Risks: very stateful code with multiple ownership transitions. Notable visible hazards:
  - `ath12k_wifi7_dp_reo_cmd_send()` can return success without freeing `dp_cmd` until a matching REO status arrives; missing status handling would leak pending commands.
  - Fragment reassembly mixes queue state, timers, saved destination descriptors, and reinjection SRNG writes; any error path inconsistency can leak link descriptors or SKBs.
  - Several manual “retry if HW CC not done” branches imply hardware/software cookie-conversion race handling; this is easy to break during refactors.
- Study notes: the file splits conceptually into five areas: REO queue management, main RX fast path, fragment/error handling, RXDMA filter setup, and REO status completion. Reading it in that order is easier than top-to-bottom.
