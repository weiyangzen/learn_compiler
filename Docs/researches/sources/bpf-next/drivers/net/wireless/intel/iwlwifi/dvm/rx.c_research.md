# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rx.c

Source group: `group-002803-5f802870e3bc`
Grouped report: `Docs/researches/groups/group-002803-5f802870e3bc_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/dvm/rx.c`
- Purpose: generic RX-side dispatcher and handlers for DVM firmware notifications, statistics, RX data frames, card-state changes, and scan/BT/P2P-related receive events.
- Important symbols/configuration: `iwl_setup_rx_handlers()` populates the command-id dispatch table; `iwl_rx_dispatch()` runs notification-wait hooks and handler lookup; `iwlagn_rx_statistics()` updates cached firmware stats and schedules calibration; `iwlagn_rx_reply_rx_phy()` caches PHY metadata; `iwlagn_rx_reply_rx()` converts RX MPDU + cached PHY data into `ieee80211_rx_status`; `iwl_force_rf_reset()` triggers an internal short scan when PHY health degrades.
- Dependencies: uses many firmware structs from DVM headers, mac80211 RX APIs (`ieee80211_rx_napi`), scan handlers from `scan.c`, calibration/power work items, and global device state bits in `priv->status`.
- Integration role: this is the host-side entry point for firmware RX traffic. It feeds normal frames to mac80211, updates long-lived statistics used for calibration and recovery, and binds command IDs to subsystem-specific handlers from scan, TX/BA, and BT code.
- Risks: MPDU processing depends on a prior cached `REPLY_RX_PHY_CMD`; if ordering changes or state is stale, frames are dropped. Security status translation must exactly match firmware bit semantics. Statistics-driven RF reset is time/threshold based and can cause disruptive recovery scans if thresholds are wrong.
- Study notes: follow the hot path `REPLY_RX_PHY_CMD` -> `REPLY_RX_MPDU_CMD` -> `iwlagn_pass_packet_to_mac80211()`. For control-plane behavior, inspect how `iwlagn_rx_statistics()` updates timers, calibration work, and RF reset decisions.
