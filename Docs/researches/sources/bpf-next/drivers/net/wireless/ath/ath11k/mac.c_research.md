# Research: sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c/chunk-7b0816f63106-00001-of-00002_research.md` |
| 2 | 262144-296667 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c/chunk-7b0816f63106-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-7b0816f63106-00001-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c`

Partial view of ath11k’s mac80211 integration layer. This chunk maps Linux `mac80211`/`cfg80211` operations onto ath11k firmware WMI commands and datapath helpers: channel/rate capability advertisement, vdev lifecycle, station association, beacon templates, scanning, keys, rate control updates, monitor mode, survey/statistics, power-save, 6 GHz TPC, and regulatory/11d handling.

Important configuration and data tables include `ath11k_2ghz_channels`, `ath11k_5ghz_channels`, `ath11k_6ghz_channels`, `ath11k_legacy_rates`, `ath11k_phymodes`, `ath11k_mac_mon_status_filter_default`, and SMPS/rate conversion helpers. These encode supported channel lists, legacy hardware rate codes, nl80211 channel-width to WMI phymode mappings, monitor RX TLV filters, and peer power-save mode mappings.

Key functional areas visible here:
- VIF/radio lookup and state: `ath11k_mac_get_arvif*`, `ath11k_mac_get_ar_by_*`, `ath11k_mac_get_target_pdev_id*`.
- Vdev lifecycle: creation/deletion, start/stop/restart, MBSSID/EMA setup, monitor vdev management, channel context assignment/switching.
- Beacon/AP handling: `ath11k_mac_setup_bcn_tmpl*`, `ath11k_control_beaconing`, color change handling, P2P IE extraction/removal, MBSSID non-transmit profile parsing.
- Peer association: `ath11k_peer_assoc_prepare()` composes `peer_assoc_params` through helpers for basic info, crypto, legacy/HT/VHT/HE/6 GHz capabilities, phymode, QoS, SMPS, NSS, and MCS masks.
- Station management: association/disassociation, fixed peer rates, RC update workqueue, 4addr, per-station TX power.
- Security/key handling: `ath11k_mac_op_set_key()`, `ath11k_install_key()`, peer key tracking, PN replay offload, group-key reinstall workaround for firmware race.
- Scanning and ROC: scan start/stop/abort, scan completion state machine, 11d scan coordination; remain-on-channel begins at the end of this chunk and is incomplete.
- TX path: management frames are queued and sent over WMI; data frames go through `ath11k_dp_tx()`. Management TX tracks pending buffers with `idr`, DMA maps SKBs, and handles PMF MIC tailroom.
- Capabilities: HT/VHT/HE capability construction from firmware pdev caps, antenna chainmask updates, HE mesh filtering, PPE threshold generation.
- Regulatory/power: TX power recalculation, firmware stats-based TX power reporting, OBSS PD, BIOS SAR, and 6 GHz TPC/TPE processing.

Dependencies are mainly Linux kernel wireless APIs (`mac80211`, `cfg80211`, `ieee80211_*`), ath11k internal WMI command helpers, DP TX/RX helpers, peer table helpers, debug/logging, RCU, completions, workqueues, spinlocks, mutexes, SKB/DMA APIs, and firmware service capability bits.

Integration role: this file is the central control-plane adapter between mac80211 callbacks and Qualcomm firmware. It translates kernel-visible state changes into WMI pdev/vdev/peer commands while keeping ath11k-local state such as `arvif->is_up`, `ar->scan.state`, `allocated_vdev_map`, key tables, channel contexts, bitrate masks, and monitor flags synchronized.

Risks and study notes:
- Many paths depend on strict lock ordering: `conf_mutex`, `data_lock`, `base_lock`, RCU read sections, and IDR locks are mixed across async callbacks and workqueues.
- Firmware operations are asynchronous and completion-based; timeout paths often attempt local cleanup, so state drift between driver and firmware is a recurring concern.
- Beacon MBSSID/EMA parsing walks IE buffers manually and depends on mac80211-provided template validity.
- Rate-mask logic has explicit unsupported cases for multiple arbitrary VHT/HE MCS selections.
- 6 GHz TPC code assumes `ieee80211_get_channel()` succeeds before dereferencing `temp_chan`.
- Key handling contains a documented firmware race around AP group-key clearing/reinstall.
- The chunk ends mid-`ath11k_mac_op_remain_on_channel()`, so ROC behavior is only partially visible.

### Chunk 2: `chunk-7b0816f63106-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath11k/mac.c`

This chunk covers late-stage mac80211 integration for ath11k: remain-on-channel scan setup, station lifecycle, `ieee80211_ops` registration, supported band/channel setup, interface-combination advertisement, wiphy capability registration, MAC allocation/destruction, and STA keepalive configuration.

Important symbols and behavior:

- `ath11k_mac_station_add()` / `ath11k_mac_station_remove()` manage peer creation/deletion around mac80211 station state transitions.
  - Allocates per-station RX stats unconditionally and TX stats when extended TX stats debugfs is enabled.
  - Calls `ath11k_peer_create()`, `ath11k_dp_peer_setup()`, and later `ath11k_dp_peer_cleanup()` / `ath11k_peer_delete()`.
  - Handles mesh-specific `WMI_PEER_USE_4ADDR`.
  - Reinstalls group keys for the first associated station when `arvif->reinstall_group_keys` is set.
  - Uses `ath11k_mac_inc_num_stations()` / `ath11k_mac_dec_num_stations()` for station accounting.

- `ath11k_mac_op_sta_state()` is the main mac80211 station-state callback.
  - Initializes `struct ath11k_sta` on `NOTEXIST -> NONE`.
  - Adds/removes peers on station creation/removal.
  - Calls `ath11k_station_assoc()` for AP/mesh/adhoc `AUTH -> ASSOC`.
  - Tracks authorization in the internal peer object.
  - For 6 GHz STA authorization, may call `ath11k_reg_handle_chan_list()` using `vif->bss_conf.power_type`.
  - On removal, contains a defensive cleanup path if a peer remains after supposed deletion.

- `ath11k_ops` binds ath11k implementation callbacks into mac80211.
  - Includes TX, scanning, key management, station state, channel context, survey, flush, SAR, remain-on-channel, WoW, debugfs, IPv6 address change, and testmode hooks.
  - Conditional members depend on `CONFIG_PM`, `CONFIG_ATH11K_DEBUGFS`, and `CONFIG_IPV6`.

- Channel and band setup:
  - `ath11k_mac_setup_channels_rates()` duplicates static 2.4 GHz, 5 GHz, and 6 GHz channel tables into `ar->mac.sbands`.
  - Uses firmware/firmware-derived regulatory capability ranges from `ar->ab->hal_reg_cap`.
  - `ath11k_mac_update_ch_list()` disables channels outside reported low/high frequency limits.
  - 6 GHz support is inferred in this chunk from `reg_cap->high_5ghz_chan >= ATH11K_MIN_6G_FREQ`.

- Interface and capability advertisement:
  - `ath11k_mac_setup_mac_address_list()` creates multiple MAC addresses when dual-station support is enabled.
  - `ath11k_mac_setup_iface_combinations()` advertises station/AP/mesh/P2P limits and dual-station combinations.
  - Extended capabilities arrays advertise channel switching, multi-BSSID, operating mode notification, TWT requester/responder, and EMA support depending on iftype.

- Registration lifecycle:
  - `ath11k_mac_allocate()` allocates one `ieee80211_hw` per radio, initializes locks, completions, work items, scan state, WMI pointers, chain masks, monitor state, and firmware stats.
  - `ath11k_mac_register()` initializes peer hash tables, assigns MAC addresses, initializes TX management IDRs, and calls `__ath11k_mac_register()` per radio.
  - `__ath11k_mac_register()` configures wiphy/mac80211 capabilities, supported ciphers, scan limits, queue limits, WoW, debugfs, regulatory setup, SAR, and calls `ieee80211_register_hw()`.
  - `ath11k_mac_unregister()` / `__ath11k_mac_unregister()` reverse registration, unregister hw, destroy IDRs, free channel tables, interface combinations, address lists, and peer hash tables.
  - `ath11k_mac_destroy()` frees `ieee80211_hw` and firmware stats.

- `ath11k_mac_vif_set_keepalive()` sends WMI STA keepalive configuration only for STA vdevs and only when `WMI_TLV_SERVICE_STA_KEEP_ALIVE` is advertised.

Dependencies visible in this chunk:

- Linux mac80211/cfg80211 APIs: `ieee80211_ops`, `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, wiphy fields/features, station states, interface types, channel bands.
- ath11k subsystems: WMI commands/capabilities, peer table management, data-path peer setup/cleanup, debugfs, regulatory handling, WoW, firmware stats, scan machinery.
- Kernel primitives: mutexes, spinlocks, completions, workqueues, delayed work, IDR, skb queues, `kzalloc`/`kmemdup`/`kfree`.

Integration role:

This code is the bridge between mac80211/cfg80211 and ath11k firmware/data-path internals. It advertises what the device can do to the kernel wireless stack, maps mac80211 lifecycle events into WMI and DP operations, and owns allocation/registration cleanup for per-radio `ieee80211_hw` instances.

Risks and sharp edges:

- Cleanup correctness is critical. Several paths allocate nested state, then unwind manually; missed frees or double frees would affect registration failure and station-add failure paths.
- Station removal has a defensive peer-table cleanup after `ath11k_peer_delete()`, suggesting peer deletion races or stale peer entries are known concerns.
- The remain-on-channel path depends on scan state, completions, and delayed timeout work; missed completion or scan-stop failure can leave firmware/mac80211 state mismatched.
- Interface combinations share one `limits` allocation across combinations; unregister/error cleanup frees `iface_combinations[0].limits`, so ownership assumptions must remain consistent.
- 6 GHz regulatory handling depends on `vif->bss_conf.power_type` being valid when a STA becomes authorized.
- MAC address derivation mutates `ar->mac_addr[4] += i`; large radio indexes or preexisting address layout assumptions could matter, though only visible behavior is simple per-radio variation.

Study notes:

- Follow `ath11k_mac_op_sta_state()` first; it shows how mac80211 station transitions map into ath11k peer, DP, authorization, and regulatory operations.
- Then read `__ath11k_mac_register()` as the central capability-advertisement routine.
- Track lock expectations: station add asserts `conf_mutex`, state changes take `conf_mutex`, peer lookup/update uses `base_lock`, and some scan state uses `data_lock`.
- For failure-path study, trace every `goto` label in `ath11k_mac_station_add()` and `__ath11k_mac_register()`.
- For ABI/config relevance, focus on the `ath11k_ops` table, wiphy feature flags, cipher suites, interface combinations, extended capabilities, and conditional compilation blocks.
