## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c`

This chunk is the later half of ath12k’s mac80211 integration layer. It handles MLO link selection/address rewriting, MAC start/stop, vdev lifecycle, channel context transitions, rate masks, survey/statistics reporting, remain-on-channel scans, regulatory/TPC power setup, wiphy capability registration, MLO setup/teardown, and allocation/destruction of `ieee80211_hw` instances.

Important symbols and flows:

- MLO TX/link helpers:
  - `ath12k_mac_get_tx_link()` selects the TX link for non-MLO and MLO STAs and rewrites 802.11 header addresses when firmware is not doing HW 802.11 encapsulation.
  - `ath12k_mlo_mcast_update_tx_link_address()` updates multicast A2 from link BSS config.
  - These rely on RCU-protected `vif->link_conf[]` and `sta->link[]`.

- MAC start/stop:
  - `ath12k_mac_op_start()` transitions `ath12k_hw` state, drains TX, starts every radio via `ath12k_mac_start()`.
  - `ath12k_mac_start()` configures WMI pdev parameters, DFS phyerr offload, PPDU stats, mesh multicast, antenna masks, channel lists, monitor status rings, LRO hash, idle PS, and publishes active pdev through RCU.
  - `ath12k_mac_op_stop()` and `ath12k_mac_stop()` cancel scan/regulatory/rfkill work, purge PPDU stats and queued channel updates, clear active pdev, synchronize RCU, and reset management TX accounting.

- VDEV lifecycle:
  - `ath12k_mac_op_add_interface()` initializes `ath12k_vif`, default link state, queues, UAPSD flag, and WMI vdev type/subtype, but defers actual vdev creation until channel assignment or scan.
  - `ath12k_mac_vdev_create()` allocates a vdev ID, prepares WMI create args, handles MBSSID/MLO fields, creates WMI vdev, creates AP peers where needed, applies offload mode, NSS, STA PS params, 11d scan preparation, TX power, RTS threshold, and DP TX attach.
  - `ath12k_mac_vdev_delete()` reverses WMI/DP/mac80211 state, frees vdev ID/stats ID, cleans peers, cached config, pending TX management IDs, and bank profile.
  - Cache helpers replay deferred TX/BSS/key configuration when a vdev is created later.

- Channel context handling:
  - `ath12k_mac_op_assign_vif_chanctx()` binds a link vif to a radio, creates vdev if needed, parses 6 GHz TPE for STA, sets puncturing bitmap, starts monitor or normal vdev unless delayed.
  - `ath12k_mac_op_unassign_vif_chanctx()` stops monitor/non-STA vdevs, handles 11d re-preparation, and aborts scans tied to the link.
  - `ath12k_mac_op_switch_vif_chanctx()` and `ath12k_mac_op_change_chanctx()` update active vifs on width/radar/puncturing changes.
  - `ath12k_mac_update_vif_chan()` restarts or stop-starts vdevs, updates peer puncturing width, handles CSA deferral for AP beacons, and restarts internal monitor vdevs.

- Regulatory and 6 GHz TPC:
  - `ath12k_mac_fill_reg_tpc_info()` derives per-power-level TX power from channel regulatory data, PSD/EIRP rules, TPE IE data, AP local power constraint, firmware-reported max power, and power type.
  - `ath12k_mac_parse_tx_pwr_env()` extracts TPE PSD or non-PSD values by client type.
  - Frequency/channel helpers build supported 2/5/6 GHz bands from firmware regulatory caps and disable out-of-range channels.

- Rate control and bitrate masks:
  - `ath12k_mac_op_set_bitrate_mask()` supports single legacy fixed rate, single-NSS masks, HE/EHT GI/LTF settings, and validation of fixed VHT/HE/EHT MCS/NSS compatibility.
  - TX aggregation is firmware-offloaded: TX A-MPDU actions return `-EOPNOTSUPP`; RX A-MPDU start/stop call DP helpers.

- mac80211 ops and reporting:
  - Implements filter, antenna get/set, RTS/fragment threshold, flush/wait TX completion, survey retrieval, STA/link statistics, remain-on-channel, GTK rekey data, and reconfig-complete recovery handling.
  - Statistics are sourced from DP peer stats and optionally firmware stats; RSSI conversion depends on `WMI_TLV_SERVICE_HW_DB2DBM_CONVERSION_SUPPORT`.

- Registration/allocation:
  - `ath12k_mac_hw_register()` configures `wiphy` capabilities, cipher suites, interface combinations, scan/ROC limits, queue sizes, MLO flags, MBSSID/EMA, offload features, WoW, regulatory init, debugfs, and finally calls `ieee80211_register_hw()`.
  - `ath12k_mac_allocate()` groups pdevs into one or more `ath12k_hw` objects, using one combined wiphy when `ag->mlo_capable`, otherwise one radio per hw.
  - `ath12k_mac_mlo_setup()` / teardown issue WMI MLO setup across partner links in an `ath12k_hw_group`.

Key dependencies visible in this chunk:

- mac80211/cfg80211 types and callbacks: `ieee80211_hw`, `ieee80211_vif`, `ieee80211_sta`, `ieee80211_chanctx_conf`, `wiphy`, `survey_info`, `station_info`.
- ath12k subsystems:
  - WMI command layer: vdev create/start/up/delete, pdev params, 11d scan, MLO setup, TPC, keepalive.
  - DP layer: peer create/delete, TX attach, RX aggregation, peer stats, bank profile, pending TX counters.
  - Regulatory/debugfs/firmware stats/rfkill/scan helpers.
- Kernel synchronization primitives: RCU, spinlocks, mutexes, completions, wait queues, delayed work, wiphy work, IDR.

Risks and sharp edges:

- Many paths depend on correct locking context: most functions assert `wiphy` lock, some require `ah->hw_mutex`, and several touch RCU-protected link state.
- MLO paths rewrite frame header addresses in-place; incorrect `link_id`, missing `link_conf`, or wrong encapsulation flag handling could produce malformed TX frames.
- Error unwinding in `ath12k_mac_vdev_create()` is complex and spans WMI vdevs, WMI peers, DP peers, list membership, maps, and stats IDs.
- Channel switch/CSA logic intentionally defers AP `VDEV_UP`; beacon template timing is a sensitive integration point.
- 6 GHz TPC calculations combine regulatory, TPE, PSD/EIRP, and firmware max-power data; off-by-one frequency segment math or missing channel lookup checks would be high impact.
- Interface combination allocation/cleanup is manual; failures must free nested `limits`, radio arrays, and band channel allocations consistently.
- `ath12k_mac_op_set_bitrate_mask()` mostly operates on `ahvif->deflink`; multi-link bitrate behavior may need careful review outside this chunk.

Study notes:

- Treat this file as the bridge between mac80211’s abstract operations and ath12k firmware/DP state machines.
- The central lifecycle is: `add_interface()` initializes only software state, `assign_vif_chanctx()` creates/starts vdevs, channel changes restart them, and `remove_interface()` deletes/unassigns all created links.
- MLO support is spread across TX link selection, vdev create/start args, multi-radio hw allocation, and group-level WMI MLO setup.
- For debugging runtime failures, track three IDs separately: mac80211 link ID, ath12k vdev ID, and firmware/hardware link or pdev ID.
