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
