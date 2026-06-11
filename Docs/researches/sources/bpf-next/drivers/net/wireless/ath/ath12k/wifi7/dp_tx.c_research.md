# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.c

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp_tx.c`
- Purpose: Wi-Fi 7 transmit datapath implementation, including TCL descriptor preparation, optional MSDU extension/HTT metadata creation, TX completion processing, and per-vdev bank configuration.
- Important symbols/config: `ath12k_wifi7_dp_tx()` is the send entrypoint; it chooses a TCL ring, fills `struct hal_tx_info`, handles encap-mode transitions, raw/SW-crypto cases, `gsn_valid` multicast metadata, DMA mapping, and ext descriptor allocation. Completion paths are `ath12k_wifi7_dp_tx_completion_handler()`, `ath12k_dp_tx_process_htt_tx_complete()`, and `ath12k_wifi7_dp_tx_complete_msdu()`. `ath12k_wifi7_dp_tx_get_vdev_bank_config()` builds bank config bitfields.
- Dependencies: generic DP TX buffer management, HAL TCL/WBM descriptor formats, peer lookup, vif/link-vif metadata, DMA mapping, mac80211 tx status APIs, and WMI service bits for dB-to-dBm handling.
- Integration role: architecture-specific TX engine behind `dp->ops->tx_get_vdev_bank_config` and the Wi-Fi 7 transmit path. It bridges mac80211 SKBs to TCL hardware rings and translates WBM/TQM/FW completions back to mac80211 status.
- Risks: TX path has many mode-dependent branches:
  - ring retry logic only runs after descriptor acquisition failure and depends on `tcl_ring_retry` support;
  - ext-desc and HTT-metadata decisions differ for raw, native Wi-Fi, ETH-offload, null frames, and SW crypto, so regressions here will be packet-type specific;
  - completion code relies on hardware cookie conversion when `CC_DONE` is set and falls back to SW lookup otherwise.
- Study notes: two completion models exist in one file: firmware-originated HTT completions and TQM-originated WBM completions. Keeping those distinct is important when tracing TX ack/accounting bugs.
