# Chunk Research: chunk_a9fdade163bb_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath11k/mac.c`
Line range: 9719-10896

## Scope Notes

This chunk starts in the middle of `ath11k_mac_op_remain_on_channel()` and continues through the end of `mac.c`. It covers remain-on-channel scan completion handling, station add/remove/state transitions, the `ieee80211_ops` table, channel/rate and interface-combination setup, MAC registration/unregistration/allocation/destruction, and STA keepalive setup.

## APIs and Entry Points

- `ath11k_mac_op_remain_on_channel()` tail, visible from line 9719: configures scan state as ROC, allocates a one-channel WMI scan request, starts the scan, waits for `ar->scan.on_channel`, and schedules `ar->scan.timeout`.
- `ath11k_mac_station_add()` initializes per-station driver state and creates firmware/data-path peer resources for a new mac80211 station.
- `ath11k_mac_station_remove()` tears down vdev-delay state, data-path peer resources, firmware peer state, station counts, and station stats allocations.
- `ath11k_mac_op_sta_state()` is the mac80211 station-state callback wired into `ath11k_ops.sta_state`; it translates mac80211 state transitions into ath11k peer create/delete, association, authorization, regulatory, and disassociation work.
- `ath11k_ops` is the exported callback table passed to `ieee80211_alloc_hw()`, binding mac80211 operations to ath11k implementations.
- `ath11k_mac_update_ch_list()` disables channels outside firmware/regulatory low/high frequency windows.
- `ath11k_get_phy_id()` maps WMI 2 GHz or 5 GHz capability flags to per-band PHY IDs from `pdev->cap`.
- `ath11k_mac_setup_channels_rates()` allocates and publishes 2 GHz, 5 GHz, and 6 GHz supported-band tables on `wiphy`.
- `ath11k_mac_setup_mac_address_list()` publishes a multi-address list for dual-station devices.
- `ath11k_mac_setup_iface_combinations()` allocates and publishes cfg80211 interface-combination limits.
- `__ath11k_mac_unregister()` and `ath11k_mac_unregister()` unregister one radio or all radios and free resources allocated during registration.
- `__ath11k_mac_register()` configures the mac80211 `hw`/`wiphy`, registers it with mac80211, applies regulatory/debugfs setup, and unwinds on error.
- `ath11k_mac_register()` initializes global MAC registration state and registers every radio in `ab->pdevs`.
- `ath11k_mac_allocate()` allocates `ieee80211_hw` instances, initializes each `struct ath11k`, attaches WMI pdev state, and initializes locks, completions, work items, queues, monitor state, and firmware stats.
- `ath11k_mac_destroy()` frees allocated `ieee80211_hw` instances and firmware stats.
- `ath11k_mac_vif_set_keepalive()` sends WMI STA keepalive settings for STA vdevs when firmware advertises support.

## Control Flow

The remain-on-channel tail uses `ar->conf_mutex` for high-level serialization and `ar->data_lock` around scan state. If the scan state was set to `ATH11K_SCAN_STARTING`, it builds a passive one-channel scan request with `ATH11K_SCAN_ID`, dwell/max scan times derived from twice `max_remain_on_channel_duration`, optional probe-request filtering on multi-pdev hardware, and `burst_duration = duration`. It calls `ath11k_start_scan()`, rolls scan state back to idle on immediate failure, waits up to three seconds for the on-channel completion, stops the scan on timeout, and schedules delayed timeout work for the requested ROC duration on success.

Station addition is a staged allocation/create path under `ar->conf_mutex`: increment station accounting, optionally reinstall group keys for the first station, allocate RX stats, create the firmware peer, optionally allocate extended TX stats, set mesh 4-address peer capability, set up data-path peer state, optionally start a delayed vdev for non-AP vdevs, and initialize average RSSI. Each failure label unwinds only the resources acquired so far.

Station removal reverses the main peer setup path: optional early vdev stop for delayed non-AP vdevs, DP peer cleanup, firmware peer delete, station-accounting decrement, and TX/RX stats frees. Unlike add, it returns early if early vdev stop fails, leaving later peer cleanup for a subsequent caller or recovery path.

`ath11k_mac_op_sta_state()` dispatches on mac80211 station transitions:

- `NOTEXIST -> NONE`: zero and initialize `ath11k_sta`, attach it to `arvif`, initialize station work items, and call station add.
- `NONE -> NOTEXIST`: cancel station work before locking, remove station, then defensively search the peer table and manually delete a stale peer entry if the normal delete path left one behind; it also decrements CFR peer tracking.
- `AUTH -> ASSOC` for AP, mesh, or adhoc: call `ath11k_station_assoc()` and update current/previous bandwidth under `data_lock`.
- `ASSOC -> AUTHORIZED`: mark peer authorized under `base_lock`; for STA vdevs that are up, send `WMI_PEER_AUTHORIZE`; for 6 GHz STA operation with channel-context and CC extension support, update the regulatory channel list using the AP power type from `vif->bss_conf`.
- `AUTHORIZED -> ASSOC`: mark peer unauthorized.
- `ASSOC -> AUTH` for AP, mesh, or adhoc: call `ath11k_station_disassoc()`.

The registration path is layered. `ath11k_mac_allocate()` creates `ieee80211_hw` objects using `ath11k_ops` and initializes per-radio software state. `ath11k_mac_register()` initializes shared peer hash state, assigns MAC addresses, initializes TX management IDR state, and calls `__ath11k_mac_register()` for each radio. `__ath11k_mac_register()` updates pdev capabilities, sets supported bands, HT/VHT/HE capabilities, interface combinations, hardware flags, wiphy features, queue sizes, data-size hooks, cipher suites, extended capabilities, regulatory state, SAR support, and finally calls `ieee80211_register_hw()`. After registration it masks monitor mode if unsupported, applies regulatory updates, optionally applies a current country code, and registers debugfs.

Unregistration calls `ieee80211_unregister_hw()`, frees pending management TX IDs, destroys the IDR, frees allocated band channel arrays, interface combinations, interface limits, and address arrays, and clears the device pointer. Destroy frees firmware stats and the `ieee80211_hw` allocation for each radio.

## State and Data Mutations

- Scan state fields touched here: `ar->scan.is_roc`, `vdev_id`, `roc_freq`, `roc_notify`, `state`, completions, and delayed timeout work.
- Station state: `arvif->num_stations`, `arvif->reinstall_group_keys`, `arsta->rx_stats`, `arsta->tx_stats`, `arsta->avg_rssi`, `arsta->arvif`, `arsta->peer_ps_state`, `arsta->bw`, `arsta->bw_prev`, and station work items.
- Peer state: firmware peers are created/deleted through ath11k peer APIs; peer authorization is mirrored in `peer->is_authorized`; stale peer cleanup mutates the peer rhash/list and `ar->num_peers`.
- Registration state: `ar->mac.sbands[*]`, `ar->supports_6ghz`, `ar->hw->wiphy` bands/features/flags/cipher suites/interface combinations/addresses/SAR capabilities, `ar->max_num_stations`, `ar->max_num_peers`, `ab->cc_freq_hz`, and `ab->free_vdev_map`.
- Allocation state: per-radio `pdev->ar`, `ar->hw`, `ar->ab`, `ar->pdev`, `ar->pdev_idx`, `ar->lmac_id`, WMI pointer, chain masks/counts, locks, completions, work items, queues, monitor flags, 11d scan state, and firmware stats.

## Dependencies

This chunk depends heavily on Linux mac80211/cfg80211 APIs: `struct ieee80211_ops`, `ieee80211_alloc_hw()`, `ieee80211_register_hw()`, `ieee80211_unregister_hw()`, `ieee80211_hw_set()`, `wiphy_ext_feature_set()`, `wiphy_read_of_freq_limits()`, station state enums, interface type enums, channel definitions, and wiphy feature/flag constants.

It also depends on ath11k subsystems defined elsewhere:

- WMI scan, peer, keepalive, service-bit, capability, and regulatory helpers such as `ath11k_wmi_start_scan_init()`, `ath11k_start_scan()`, `ath11k_scan_stop()`, `ath11k_wmi_set_peer_param()`, `ath11k_wmi_sta_keepalive()`, and `ath11k_wmi_supports_6ghz_cc_ext()`.
- Peer table helpers such as `ath11k_peer_create()`, `ath11k_peer_delete()`, `ath11k_peer_find()`, `ath11k_peer_rhash_delete()`, `ath11k_peer_rhash_tbl_init()`, and `ath11k_peer_rhash_tbl_destroy()`.
- Data-path setup/cleanup helpers `ath11k_dp_peer_setup()` and `ath11k_dp_peer_cleanup()`.
- Capability, channel, rate, and hardware-parameter data such as `ath11k_2ghz_channels`, `ath11k_5ghz_channels`, `ath11k_6ghz_channels`, `ath11k_g_rates`, `ath11k_a_rates`, `TARGET_NUM_STATIONS()`, `TARGET_NUM_PEERS_PDEV()`, and `TARGET_NUM_VDEVS()`.
- Regulatory and power helpers such as `ath11k_reg_init()`, `ath11k_regd_update()`, `ath11k_reg_set_cc()`, and `ath11k_reg_handle_chan_list()`.
- Optional subsystems gated by config or service bits: WoW, debugfs, testmode, IPv6 address changes, BIOS SAR, NLO scheduled scan, RTT/FTM responder, BSS color offload, multi-BSSID, CFR, and mesh.

## Error Handling and Cleanup

The chunk uses kernel-style `goto` unwinds for allocation and registration failures. Station-add unwind paths free TX/RX stats, delete the firmware peer, and decrement station accounting as appropriate. Channel/rate setup frees previously allocated lower-band channel arrays when a later band allocation fails. Registration unwind frees interface combinations and channels and clears the `ieee80211` device pointer; if registration already succeeded, it unregisters the hardware before freeing local allocations.

The radio-level register loop cleans up only radios that successfully completed `__ath11k_mac_register()` and destroys the shared peer rhash table on failure. The allocation loop calls `ath11k_mac_destroy()` on failure, which frees all already assigned `pdev->ar` instances.

## Risks and Edge Cases

- The chunk begins after the `ATH11K_SCAN_IDLE` case setup started, so the full remain-on-channel function signature and all entry checks are outside this line range. The visible code assumes the scan state machine and completions were initialized before the excerpt.
- `ath11k_mac_station_remove()` returns immediately when `ath11k_mac_stop_vdev_early()` fails, so peer cleanup, station count decrement, and stats freeing are skipped on that error path.
- `ath11k_mac_op_sta_state()` manually frees a stale peer after `ath11k_mac_station_remove()` under both `tbl_mtx_lock` and `base_lock`; correctness depends on peer table/list ownership rules outside this chunk.
- `ath11k_mac_setup_iface_combinations()` makes both interface-combination entries share the same `limits` array. This is intentional for cleanup, which frees only `iface_combinations[0].limits`, but it means any later mutation of limits affects both combinations.
- `ath11k_mac_setup_channels_rates()` can set `ar->supports_6ghz = true`; no reset is visible on partial failure or repeated setup, so caller lifecycle assumptions matter.
- The registration path calls `ieee80211_register_hw()` before masking monitor mode when monitor support is absent; the in-code comment acknowledges a short race where monitor mode is temporarily exposed.
- `ath11k_mac_setup_mac_address_list()` silently ignores allocation failure, leaving `wiphy->addresses` unset even when dual-station support exists.
- `ath11k_mac_register()` increments `ar->mac_addr[4]` by radio index when using a base MAC address; carry/overflow handling is not visible here.
- `ath11k_mac_allocate()` contains a FIXME about calling `ath11k_wmi_pdev_attach()` for `wmi[0]` even though it may already be initialized during attach.

## Unresolved Cross-Chunk References

- The beginning of `ath11k_mac_op_remain_on_channel()` and the implementation of `ath11k_mac_op_cancel_remain_on_channel()` are outside this chunk; they are needed to fully validate ROC state transitions and cancellation behavior.
- Definitions of `struct ath11k`, `struct ath11k_base`, `struct ath11k_vif`, `struct ath11k_sta`, peer structures, hardware parameters, and scan state enums are outside this chunk.
- Many callbacks assigned in `ath11k_ops` are implemented earlier in `mac.c` or other files and are not researched here.
- Helper functions for station association/disassociation, key reinstall, delayed vdev start/stop, CFR tracking, WMI commands, DP peer setup, regulatory updates, WoW, debugfs, firmware stats, and peer hash management are referenced but not defined in this chunk.
- Since this chunk ends at EOF, there are no later same-file references after line 10896, but externally visible functions here are used by the ath11k core attach/detach lifecycle outside this file.
