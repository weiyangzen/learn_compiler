# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c/chunk-b32ef19e5bc3-00001-of-00002_research.md` |
| 2 | 262144-271831 | `Docs/researches/chunks/sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c/chunk-b32ef19e5bc3-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-b32ef19e5bc3-00001-of-00002`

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

### Chunk 2: `chunk-b32ef19e5bc3-00002-of-00002`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/mac.c`

This chunk is the tail of ath10k mac80211/wiphy registration setup plus `ath10k_mac_unregister()`. It configures advertised wireless capabilities based on firmware services, hardware parameters, kernel config, and runtime flags, then registers the device with mac80211 via `ieee80211_register_hw()`.

Important symbols and configuration:
- `ar->hw->wiphy`: main cfg80211 capability surface populated here.
- Firmware service gates via `test_bit(..., ar->wmi.svc_map)`, including NLO, beacon offload, TDLS, RTT responder, TX power per peer, peer TID configs, spoofed/random MAC support, and per-packet software encryption.
- mac80211 feature flags set with `ieee80211_hw_set()`, including aggregation, TDLS features, TX encapsulation offload, and TDLS buffer STA support.
- cfg80211 feature/ext-feature exposure through `wiphy->features`, `wiphy->flags`, and `wiphy_ext_feature_set()`.
- Interface-combination tables selected by `ar->running_fw->fw_file.wmi_op_version`, with special handling for TLV adaptive OCS and 10.4 different beacon interval support.
- `CONFIG_ATH10K_DFS_CERTIFIED` enables DFS detector initialization and teardown.
- `ar->hw_params` controls multicast registration, dynamic SAR, cipher-suite count, raw/hardware checksum behavior, and coverage-class support.

Dependencies and integration role:
- Integrates ath10k hardware/firmware capability discovery into Linux mac80211/cfg80211 registration.
- Depends heavily on WMI service bits and hardware parameter tables to avoid advertising unsupported features.
- Calls regulatory setup through `ath10k_mac_init_rd()` and `ath_regd_init()`.
- Registers with mac80211 only after capability, regulatory, DFS, cipher, queue, and interface-mode setup is complete.
- `ath10k_mac_unregister()` mirrors cleanup: unregister hw, exit DFS detector if present, free allocated 2GHz/5GHz channel arrays, and detach the IEEE80211 device pointer.

Risks and edge cases:
- Incorrect WMI service detection can expose unsupported nl80211/mac80211 capabilities to userspace.
- The cipher-suite count is validated, but invalid values are corrected to `8`, which is a visible fallback worth checking against the actual `cipher_suites` layout elsewhere.
- Error paths must stay aligned with allocation/initialization order; this chunk frees channel arrays and DFS detector state on failure.
- `ar->ops` callbacks are nulled conditionally for unsupported `set_tid_config` and `set_coverage_class`, so callers must tolerate missing ops.
- Interface-combination selection is firmware-version-sensitive; unsupported or unset WMI op versions return `-EINVAL`.

Study notes:
- This is a capability-advertisement hub: compare each advertised flag with the corresponding firmware service bit or hardware parameter.
- Pay close attention to ordering around `ieee80211_register_hw()`: features added after registration, such as AP VLAN software iftypes, may have different visibility semantics than pre-registration fields.
- The unregister path is short and assumes registration-time allocations live in `ar->mac.sbands[...]`; any future allocation added in registration needs matching cleanup on all error labels and unregister.
