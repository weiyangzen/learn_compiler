# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rx.c

Source group: `group-002818-4c8cb830363c`
Grouped report: `Docs/researches/groups/group-002818-4c8cb830363c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/mvm/rx.c`
- Purpose: RX datapath and RX/statistics notification handling. For rate control, its key role is producing RSSI/rate observations and feeding them into MVM/mac80211 state.
- Important symbols: `iwl_mvm_rx_rx_phy_cmd()` caches PHY metadata for the following MPDU; `iwl_mvm_rx_rx_mpdu()` builds `ieee80211_rx_status`, performs decryption/status translation, updates RSSI, and hands frames to mac80211; `iwl_mvm_get_signal_strength()` fills per-chain signal fields; `iwl_mvm_handle_rx_statistics*()` parses multiple FW statistics formats.
- Dependencies: FW RX and statistics packet layouts, mac80211 RX APIs, RCU station lookup tables, and rate-scaling hooks such as `rs_update_last_rssi()` and `iwl_mvm_update_frame_stats()`.
- Integration role: `rs_update_last_rssi()` is called on received frames for known stations, so RX signal observations directly influence initial/optimal rate choices in `rs.c`; stats handling also updates beacon/CQM/TCM state used by broader link-management logic.
- Risks: notification parsing is highly versioned (`legacy`, TLV v14/v15, system stats v3/v4) and length-checked; decryption/drop behavior depends on detailed firmware status bits; visible bug risk in `iwl_mvm_stat_iterator_all_links()` because `mvmvif` is referenced in `ARRAY_SIZE(mvmvif->link)` before assignment.
- Study notes: this file is where firmware rate metadata becomes mac80211-visible RX encoding (`HT`, `VHT`, bandwidth, SGI, LDPC, BF), and where per-station RSSI history that seeds rate selection is refreshed.
