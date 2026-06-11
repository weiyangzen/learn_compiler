## `sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c`

**Purpose:** This is the ath10k mac80211 integration layer for Qualcomm/Atheros 802.11ac devices. It translates mac80211/cfg80211 operations into ath10k WMI/HTT firmware commands, manages virtual interfaces, peers, keys, scans, channel contexts, TX paths, power save, regulatory state, and advertised HT/VHT capabilities.

**Important symbols/configuration:**
- Rate/channel capability tables: `ath10k_rates`, `ath10k_rates_rev2`, `ath10k_2ghz_channels`, `ath10k_5ghz_channels`, SAR ranges/capability.
- Main callback table: `static const struct ieee80211_ops ath10k_ops`, wiring mac80211 operations such as `.tx`, `.start`, `.stop`, `.add_interface`, `.set_key`, `.sta_state`, `.hw_scan`, `.set_bitrate_mask`, chanctx callbacks, SAR, WoW, debugfs, and testmode.
- Lifecycle entry points: `ath10k_mac_create()`, `ath10k_mac_destroy()`, `ath10k_mac_register()`, plus `ath10k_start()`, `ath10k_stop()`, `ath10k_halt()`.
- Interface/peer management: `ath10k_add_interface()`, `ath10k_remove_interface()`, `ath10k_peer_create()`, `ath10k_peer_delete()`, `ath10k_peer_cleanup*()`, `ath10k_sta_state()`.
- TX path selection and submission: `ath10k_mac_tx_h_get_txmode()`, `ath10k_mac_tx_h_get_txpath()`, `ath10k_mac_tx()`, `ath10k_mac_tx_submit()`, `ath10k_mac_op_tx()`, `ath10k_mac_tx_push_txq()`.
- Crypto/key handling: `ath10k_send_key()`, `ath10k_install_key()`, `ath10k_set_key()`, WEP peer-key helpers, default key index handling.
- Channel/DFS/monitor handling: `chan_to_phymode()`, `ath10k_monitor_recalc()`, CAC helpers, chanctx add/remove/change/assign/switch callbacks.
- Capability construction: `ath10k_get_ht_cap()`, `ath10k_create_vht_cap()`, `ath10k_mac_setup_ht_vht_cap()`.
- Rate control/bitrate masks/TID config: `ath10k_peer_assoc_prepare()`, HT/VHT peer-assoc helpers, `ath10k_mac_op_set_bitrate_mask()`, `ath10k_mac_op_set_tid_config()`, `ath10k_mac_op_reset_tid_config()`.

**Dependencies:** The file is tightly coupled to Linux wireless subsystems (`mac80211`, `cfg80211`, `nl80211`), kernel synchronization primitives, DMA/sk_buff handling, ACPI/OF helpers, and ath10k internal modules: `core`, `hif`, `wmi`, `htt`, `txrx`, `debug`, `testmode`, `wow`, and `leds`. Most hardware actions are delegated to WMI/HTT helpers such as `ath10k_wmi_vdev_*`, `ath10k_wmi_peer_*`, `ath10k_htt_tx()`, and firmware feature/service bitmaps.

**Integration role:** This file is the central adapter between generic wireless stack events and ath10k firmware state. mac80211 calls into `ath10k_ops`; this layer validates state, updates driver-private `ath10k_vif`/`ath10k_sta`/peer bookkeeping, chooses firmware modes and parameters, then submits WMI or HTT commands. It also registers user-visible capabilities through `wiphy`/`ieee80211_hw`, including interface combinations, channel bands, crypto suites, antenna masks, power save, monitor support, and SAR.

**Risks and fragile areas:**
- Heavy locking requirements: many helpers require `conf_mutex`, `data_lock`, or `htt.tx_lock`; lock ordering matters because workers and mac80211 callbacks interact.
- Firmware-version conditionals are pervasive. Behavior depends on service bits and feature flags such as beacon offload, WMI management TX, peer fixed rate, sync delete commands, raw mode, DFS, SAR, and TDLS.
- Peer/vdev accounting is delicate: `num_peers`, `num_stations`, `free_vdev_map`, peer maps, and cleanup paths must stay consistent across failures and firmware restarts.
- Key handling has many special cases, especially static WEP, group-key deletion, TDLS authorization, raw mode IV generation, and ciphers intentionally left to software.
- TX path conversion mutates packet headers for Native WiFi/Ethernet/raw modes; wrong mode selection can break encryption, status reporting, TDLS, or off-channel management frames.
- Beacon handling uses DMA-coherent or HL buffers to avoid firmware use-after-free issues; cleanup timing is intentionally conservative.
- Several comments mark workarounds or incomplete behavior, including DFS/CAC monitor assumptions, channel-list modes, fragmentation unsupported behavior, peer stats/rate parsing tables, and firmware-specific hidden SSID restart logic.

**Study notes:** Read this as a state-machine bridge, not a standalone MAC implementation. The useful flow is: `ieee80211_ops` callback -> `ath10k_vif`/`ath10k_sta` state update -> WMI/HTT command -> completion or firmware event. For debugging, first identify whether the issue is interface lifecycle, peer association, key install, TX submission, scan/ROC, or channel context, then follow the corresponding helper chain. Pay close attention to feature gates and comments labeled workaround/FIXME; many branches encode known firmware limitations rather than generic 802.11 logic. The provided chunk ends mid-`ath10k_mac_register()`, so registration details after `ar->hw->wiphy-` are not visible here.
