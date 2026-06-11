# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c/chunk-f354de607b2c-00001-of-00002_research.md` |
| 2 | 262144-418480 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c/chunk-f354de607b2c-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-f354de607b2c-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/mac.c` (chunk 1/2)

Partial view of the ath12k MAC-layer glue. This chunk is the main bridge between `mac80211/cfg80211` state and ath12k firmware/WMI operations for channel/rate capability advertisement, vdev/peer lifecycle, scanning, beaconing, MLO link management, key install, and per-station rate control updates.

- **Purpose**
  - Declares static PHY metadata used to expose capabilities: 2/5/6 GHz channel tables, legacy rates, `ath12k_phymodes`, default monitor TLV filters, SMPS mapping.
  - Converts kernel/mac80211 concepts into firmware-facing WMI arguments: phy mode strings, RU/GI/bandwidth conversions, legacy ratecode lookup, per-peer assoc structs, beacon templates, OBSS PD config, tx power, fixed-rate programming.
  - Owns major MAC control flows: monitor vdev start/stop/delete, AP beacon bring-up, STA/AP association/disassociation, scan orchestration, station state transitions, MLO link add/remove/activation, key install/remove, WMM/U-APSD config, and management-frame-over-WMI transmit.

- **Important symbols / configuration**
  - Static capability tables:
    - `ath12k_2ghz_channels`, `ath12k_5ghz_channels`, `ath12k_6ghz_channels`
    - `ath12k_legacy_rates`
    - `ath12k_phymodes[band][chan_width]`
    - `ath12k_mac_mon_status_filter_default`
  - Exported helpers used elsewhere:
    - `ath12k_mac_he_convert_tones_to_ru_tones`
    - `ath12k_mac_eht_gi_to_nl80211_eht_gi`
    - `ath12k_mac_eht_ru_tones_to_nl80211_eht_ru_alloc`
    - `ath12k_mac_bw_to_mac80211_bw`
    - `ath12k_mac_hw_ratecode_to_legacy_rate`
    - multiple `ath12k_mac_op_*` entry points for mac80211
  - Core control structs/fields touched heavily:
    - `ath12k`, `ath12k_base`, `ath12k_hw`
    - `ath12k_vif` / `ath12k_link_vif`
    - `ath12k_sta` / `ath12k_link_sta`
    - firmware-facing `ath12k_wmi_peer_assoc_arg`, `ath12k_wmi_vdev_up_params`, `ath12k_wmi_scan_req_arg`
  - Concurrency assumptions are explicit:
    - many functions require `lockdep_assert_wiphy(...)`
    - RCU dereferences for `vif->link_conf[]`, `sta->link[]`, peer tables
    - completion-based firmware synchronization: `vdev_setup_done`, `vdev_delete_done`, `peer_assoc_done`, `install_key_done`, scan completions

- **Dependencies and integration role**
  - Integrates directly with `mac80211`/`cfg80211` for vif/bss/sta callbacks, beacon templates, scan completion, channel contexts, rate masks, HE/EHT capability structures, and connection-loss handling.
  - Integrates with ath12k subsystems:
    - WMI command layer for vdev/peer/config/stat/scan operations
    - DP layer for peer setup/cleanup, replay offload, monitor ring config, peer lookup
    - regulatory/11d handling and per-radio capability data
  - Multi-link operation is a first-class concern here:
    - link-local `arvif/arsta` objects are allocated, assigned, cached, removed, and synchronized against mac80211 link arrays
    - peer assoc includes MLO metadata, link activation decisions, partner-link enumeration, and per-device active-link constraints

- **Notable logic areas in this chunk**
  - **Beaconing/AP templates**
    - `ath12k_mac_setup_bcn_tmpl*`, `ath12k_control_beaconing`, `ath12k_mac_bcn_tx_event`
    - handles EMA beacons, MBSSID non-transmitted profiles, beacon protection detection, P2P IE extraction/removal, CSA/color-change countdown updates
  - **Peer association**
    - `ath12k_peer_assoc_prepare` builds WMI assoc args by composing helpers for crypto, legacy/HT/VHT/HE/EHT rates, QoS, SMPS, phymode, 6 GHz HE, and MLO
    - substantial rate-cap intersection logic against user bitrate masks and peer advertised NSS/MCS
  - **Scan path**
    - `ath12k_mac_op_hw_scan`, `ath12k_mac_initiate_hw_scan`, `ath12k_scan_abort/stop`, `ath12k_scan_vdev_clean_work`
    - splits a single mac80211 scan request across radios when needed, may create temporary scan link-vifs, and cleans them asynchronously
  - **Station state machine**
    - `ath12k_mac_op_sta_state` and helpers translate mac80211 `sta_state` transitions into peer create/delete/assoc/authorize flows, including special MLO handling
  - **Keys**
    - `ath12k_install_key`, `ath12k_mac_set_key`, `ath12k_clear_peer_keys`
    - includes STA-specific ordering workaround: group key may be cached until pairwise key is installed
  - **Capability advertisement**
    - `ath12k_create_ht_cap`, `ath12k_create_vht_cap`, `ath12k_mac_copy_he_cap`, `ath12k_mac_copy_eht_cap`
    - derives advertised capabilities from pdev/fw caps and configured chainmasks, with interface-type-specific filtering

- **Risks / sharp edges visible here**
  - Heavy reliance on correct lock context; many helpers assume wiphy lock or RCU protection and dereference link objects directly.
  - Several firmware workarounds/fallbacks are embedded:
    - invalid/missing HT RX MCS map fallback
    - VHT MCS 10/11 masking
    - pairwise-before-group-key install requirement
    - permissive defaults for unknown RU/GI/bandwidth mappings
  - State management is broad and cross-cutting:
    - same file mutates scan state, vdev counts, key cache, peer tables, MLO link maps, tx power, and rate-control state
    - failures mid-transition can leave cached/deferred work to clean up later
  - MLO logic is nontrivial:
    - uses separate link IDs and logical link indices
    - mixes default-link storage with dynamically allocated link objects
    - active-link selection depends on DBS/SBS hardware-mode frequency rules
  - Some helpers intentionally return fallback values instead of errors (`RATE_INFO_BW_20`, RU 26, etc.), which can hide unsupported inputs.

- **Study notes**
  - Read this file as a set of pipelines:
    - mac80211 callback -> link/vif/sta lookup -> WMI arg construction -> firmware sync/completion -> DP bookkeeping
  - The most reusable mental model is `ath12k_link_vif` / `ath12k_link_sta`; most modern logic is link-scoped even when the public callback is vif/sta scoped.
  - For debugging behavior, track these categories separately:
    - vdev lifecycle
    - peer lifecycle
    - scan lifecycle
    - beacon/template lifecycle
    - key lifecycle
  - For chunk 2, expect the remainder of management-tx handling plus other mac ops and teardown paths that complement the callbacks defined here.

### Chunk 2: `chunk-f354de607b2c-00002-of-00002`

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
