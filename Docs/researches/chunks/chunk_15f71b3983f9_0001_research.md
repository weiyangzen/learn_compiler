# Chunk Research: chunk_15f71b3983f9_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath10k/mac.c`  
Line range: 1-10095

## Scope And Role

This chunk contains nearly all of the ath10k mac80211 integration layer. It maps Linux mac80211/cfg80211 operations onto ath10k firmware-facing WMI/HTT commands, manages vdevs, peers, station association, key installation, scan/ROC state, monitor/CAC behavior, TX queueing, channel contexts, bitrate/TID controls, capability advertisement, and the beginning of `ath10k_mac_register()`.

The chunk stops mid-way through `ath10k_mac_register()`, after initial band/channel/capability setup and before the rest of wiphy feature registration, hardware registration, cleanup labels, and `ath10k_mac_unregister()`.

## APIs And Entry Points In This Chunk

- Rate and capability helpers: `ath10k_mac_hw_rate_to_idx()`, `ath10k_mac_bitrate_to_idx()`, `ath10k_mac_setup_ht_vht_cap()`, `ath10k_create_vht_cap()`, `ath10k_get_ht_cap()`, bitrate-mask and peer-rate conversion helpers.
- Resource and regulatory setup: `ath10k_mac_ext_resource_config()`, `ath10k_update_channel_list()`, `ath10k_regd_update()`, `ath10k_reg_notifier()`, WRDD regulatory helpers, and the first part of `ath10k_mac_register()`.
- Crypto/key APIs: `ath10k_set_key()`, `ath10k_set_default_unicast_key()`, WMI install/delete helpers, static WEP peer-key handling, and software-fallback decisions for management/BIP ciphers.
- Peer/vdev lifecycle: `ath10k_peer_create()`, `ath10k_peer_delete()`, peer cleanup helpers, `ath10k_add_interface()`, `ath10k_remove_interface()`, `ath10k_vdev_start()`, `ath10k_vdev_restart()`, and `ath10k_vdev_stop()`.
- Monitor/DFS/CAC handling: monitor vdev create/start/stop/delete/recalc helpers, `ath10k_start_cac()`, `ath10k_stop_cac()`, `ath10k_recalc_radar_detection()`, and channel-context radar hooks.
- Beacon and AP/IBSS control: beacon/probe response template setup, P2P IE offload/removal, hidden SSID restart workaround, CSA countdown work, AP beaconing control, and IBSS ATIM/BSSID handling.
- Station management: `ath10k_sta_state()`, `ath10k_station_assoc()`, `ath10k_station_disassoc()`, `ath10k_bss_assoc()`, `ath10k_bss_disassoc()`, TDLS peer updates, QoS/UAPSD configuration, peer assoc argument builders for basic/crypto/rates/HT/VHT/phymode/QoS.
- TX path: `ath10k_mac_op_tx()`, `ath10k_mac_op_wake_tx_queue()`, `ath10k_mac_tx_push_txq()`, HTT/WMI management TX workers, offchannel TX worker, queue pause/unpause helpers, and TX frame format conversion.
- Scan and ROC: `ath10k_hw_scan()`, `ath10k_cancel_hw_scan()`, `ath10k_remain_on_channel()`, `ath10k_cancel_remain_on_channel()`, scan state finish/abort/timeout/start helpers.
- mac80211 operations table: `ath10k_ops` wires callbacks for TX, start/stop, config, interface lifecycle, keys, station state, WMM, scan, ROC, channel contexts, survey, bitrate masks, TID config, WoW, debugfs, testmode, and SAR.
- Device lifecycle helpers: `ath10k_mac_create()`, `ath10k_mac_destroy()`, `ath10k_start()`, `ath10k_stop()`, `ath10k_halt()`, `ath10k_drain_tx()`, and `ath10k_mac_wait_tx_complete()`.

## Major Data And Tables

- Legacy rate tables `ath10k_rates` and `ath10k_rates_rev2` define CCK/OFDM bitrate-to-hardware-code mappings, with `ath10k_a_rates`, `ath10k_g_rates`, and rev2 aliases used for 5 GHz and 2.4 GHz bands.
- SAR capability data exposes two frequency ranges, 2402-2494 MHz and 5170-5875 MHz, as `NL80211_SAR_TYPE_POWER`.
- Static `ieee80211_ops ath10k_ops` is the central mac80211 callback table copied in `ath10k_mac_create()`.
- Channel tables `ath10k_2ghz_channels` and `ath10k_5ghz_channels` seed wiphy supported bands during registration.
- Interface-combination tables describe normal, 10.x, TLV, TLV-QCS, and 10.4 firmware interface limits, including optional mesh and DFS radar widths.
- HT/VHT rate lookup tables map NSS/MCS/GI/bandwidth combinations back into `rate_info` fields for station statistics.
- Per-vif and per-station TID configuration arrays are stored in `struct ath10k_vif` and `struct ath10k_sta`, then translated to `wmi_per_peer_per_tid_cfg_arg`.

## Control Flow Summary

Hardware start enters through `ath10k_start()`. It drains old TX work, transitions `ar->state`, powers HIF/core, configures rfkill, PMF QoS, dynamic bandwidth, spoofed probe OUI, adaptive QCS/CCA, burst, idle PS, antenna masks, ARP AC override, ANI, peer stats, BT coexistence, optional baseband timing from DT, regulatory state, spectral scanning, thermal throttling, and radar confirmation state. Failure unwinds through core stop, HIF power-down, and `ATH10K_STATE_OFF`.

Hardware stop enters through `ath10k_stop()`. It drains TX, then under `conf_mutex` halts the device unless the state is already off or in the special restarting/suspend path. `ath10k_halt()` clears CAC/monitor/filter/TX pause state, stops monitor vdevs, finishes scans, cleans peers, stops radar confirmation, stops core and HIF, and frees per-vif beacon buffers.

Interface creation in `ath10k_add_interface()` initializes `ath10k_vif`, assigns a free vdev ID, derives WMI vdev type/subtype from mac80211 interface type, configures per-vif queues, allocates stable beacon buffers for AP/IBSS/mesh, validates crypto/raw-mode compatibility, creates the WMI vdev, optionally disables 4-address source learning, adds the vif to `ar->arvifs`, disables firmware keepalive, configures TX offload, NSS, AP/IBSS self-peer, AP kickout, STA power-save parameters, TXBF, RTS threshold, TX power, FTM responder role, and monitor recalculation. Failure paths delete self-peers/vdevs, restore the free vdev map, unlink the vif, and free beacon memory.

Interface removal cancels vif work, stops spectral per-vif state, removes the vif from lists, deletes AP/IBSS self-peer and vdev, waits for firmware delete completion when supported, repairs stale peer/vif mappings, frees beacon and P2P NoA state, cleans peer leftovers, unreferences txq pointers in pending HTT TX, recalculates monitor and TX power state, and unlocks all vif TX pause reasons.

Channel assignment starts a WMI vdev on the assigned `chanctx`, marks the vif started, applies power-save and CTS protection, and optionally enables peer stats via pktlog. Unassignment downs monitor vdevs, stops the WMI vdev, and marks it not started. Channel switches stop the monitor vdev first, down affected vdevs, update `ar->rx_channel`, refresh beacon/probe templates, restart each vdev on the new definition, bring it back up, and recalculate monitor state.

Station creation uses mac80211 state transitions. NOTEXIST-to-NONE initializes `ath10k_sta`, txqs, station counters, optional debug TX stats, creates a WMI peer, records peer ID, and handles TDLS state if needed. AUTH-to-ASSOC builds a WMI peer assoc command from mac80211 station capabilities and configures QoS, SMPS, legacy RTS/CTS behavior, WEP peer keys, and optional per-TID settings. Deletion reverses peer state, TDLS state, station counters, peer maps, debug stats, and txq references.

Scanning and remain-on-channel share `ar->scan.state`. Both move IDLE to STARTING under `data_lock`, initialize completions, fill WMI scan arguments, call `ath10k_start_scan()`, and rely on WMI scan events plus timeout work to finish or abort. ROC additionally waits for an on-channel completion and reports remain-on-channel expiry when scan finish sees an ROC scan.

TX flow selects one of raw, Native WiFi, Ethernet, HTT management, or WMI management paths. `ath10k_mac_tx_h_fill_cb()` annotates skb control data with vif/txq/airtime/cipher/noack/raw flags. Data may be converted from 802.11 to 802.3, QoS control may be stripped for Native WiFi, P2P NoA may be appended to probe responses, sequence numbers may be updated, and offchannel frames may be queued until a temporary peer can be created. HTT pending counters and management counters are incremented before submission and decremented by completion/error paths outside or below this chunk.

## State And Synchronization

- `ar->conf_mutex` protects most firmware command sequencing, vdev/peer lifecycle, registration-time configuration, scan start/abort, channel contexts, and power-state transitions.
- `ar->data_lock` protects peer maps/lists in atomic contexts, scan state fields, beacon skb state, `rx_channel`, radar confirmation state, station rate-update shadow fields, and peer key arrays.
- `ar->htt.tx_lock` protects global and per-vif TX pause bitmaps, HTT pending counters, pending TX idr scans, and queue wake/stop decisions.
- Completions synchronize firmware events for vdev setup/delete, peer create/delete, key install, scan start/complete/on-channel, offchannel TX completion, BSS survey, peer stats info, and recovery.
- Important mutable ath10k fields include `ar->state`, `free_vdev_map`, `num_peers`, `num_stations`, `num_started_vdevs`, `monitor_started`, `monitor_arvif`, `filter_flags`, `scan`, `rx_channel`, `tx_paused`, `tx_power_2g_limit`, `tx_power_5g_limit`, `radar_conf_state`, and wiphy band/capability pointers.
- Important per-vif fields include `vdev_id`, `vdev_type`, `vdev_subtype`, `is_started`, `is_up`, `aid`, `bssid`, AP SSID/hidden state, beacon buffer/SKB state, WMM parameters, power-save/UAPSD state, bitrate masks, WEP keys, default WEP index, TX power, FTM responder state, TX pause bitmap, and TID defaults.
- Important per-station fields include owning `arvif`, peer ID, peer PS state, changed rate-control bits, BW/NSS/SMPS shadows, TX stats pointer, last/rx/tx bitrate data, unicast cipher, and per-TID override arrays.

## Dependencies

This chunk depends on mac80211/cfg80211 APIs for callbacks, station/vif/chanctx iteration, scans, remain-on-channel, beacon/probe templates, rate masks, key configuration, survey reporting, interface combinations, SAR specs, and hardware registration.

Firmware interaction is almost entirely through ath10k WMI and HTT helpers: vdev create/delete/start/stop/up/down/restart, peer create/delete/assoc/set-param, key install, scan start/stop/channel list/regdomain, pdev/vdev parameter setters, WMM configuration, STA/AP power-save parameters, management TX, beacon/probe template upload, TDLS state, per-TID config, rfkill, adaptive CCA/QCS, pktlog, BSS channel survey, peer stats info, and HTT TX submission/flush.

Internal ath10k dependencies include `core`, `hif`, `htt`, `txrx`, `debug`, `testmode`, `wmi-tlv`, `wmi-ops`, `wow`, `leds`, thermal, spectral, DFS detector, regulatory helpers from ath common, and firmware feature/service bitmaps.

Kernel dependencies include DMA mapping/coherent allocation, skb queues, workqueues and delayed work, completions, spinlocks/mutexes/RCU, ACPI WRDD parsing, device-tree property lookup, random MAC/key bytes, bitfield helpers, endian conversions, and net/ether helpers.

## Risks And Edge Cases

- The file contains many firmware-version workarounds. Changing command order around vdev restart/up/down, beacon offload, monitor vdevs, CAC, hidden SSID, NullFunc TX mode, WEP default key index, or UAPSD can regress specific firmware branches.
- Several state transitions rely on firmware events arriving before timeouts. Timeout fallback often cleans host state anyway, which preserves forward progress but may hide firmware desynchronization.
- Peer accounting is split between WMI event-driven peer maps and host counters. Error paths manually decrement `num_peers` in some places and cleanup stale peer maps in others; double-decrement or missed cleanup is a maintenance risk.
- `ath10k_clear_vdev_key()` uses a loop that scans peer keys under `data_lock` and then installs/deletes keys without the lock. The intended incremental pattern is fragile and depends on `conf_mutex` excluding peer teardown.
- Static WEP has special-case duplicate pairwise/groupwise installs and per-peer replication. IBSS/static-WEP behavior is explicitly described as hacky and could break with multi-vif or peer lookup changes.
- TX ownership is subtle: `ath10k_mac_tx_submit()` frees skbs on failure, while pending counters are adjusted by callers depending on selected HTT/WMI path. Adding a new TX path requires matching ownership and counter semantics.
- Offchannel TX may create a temporary peer using `ar->scan.vdev_id`; if scan/ROC state and queued frame state diverge, peer creation/deletion can affect a legitimate peer. The code tries to detect an existing peer before deletion.
- Monitor vdev recalculation is intertwined with filter flags, DFS CAC, special monitor interfaces, and channel context count. Multi-channel DFS is explicitly guarded as untested.
- Beacon buffer handling differs for high-latency devices and DMA devices. The stable buffer is a workaround for missing beacon TX completion and carries explicit security/stale-DMA concerns.
- Rate mask support is constrained by firmware VHT MCS encoding. Some unsupported masks can be expressed only with peer fixed-rate support; otherwise the driver rejects them or falls back to vdev-wide fixed-rate/NSS parameters.
- The HT/VHT rate-info lookup tables cover NSS 1 and 2 only in this chunk; warnings handle unsupported values, but peer stats on wider NSS devices may produce incomplete `rate_info`.
- `ath10k_mac_register()` is cut off in this chunk. The cleanup labels referenced by early allocation failures are not visible here, so memory ownership for copied channel arrays cannot be fully confirmed from this range alone.

## Unresolved Cross-Chunk References

- The remainder of `ath10k_mac_register()` after line 10095 is outside this chunk. Missing pieces include the rest of wiphy feature/cipher/interface-combination setup, final `ieee80211_register_hw()` call, error cleanup labels, and registration-side calls to debug, thermal, spectral, LED, WoW, or regulatory helpers.
- `ath10k_mac_unregister()` is outside the range; unregister cleanup symmetry for channels, debugfs, thermal, spectral, LED, and wiphy state is unresolved here.
- Most WMI/HTT command implementations, event handlers that complete the many completions, peer map population from firmware events, and TX completion accounting live in other ath10k files.
- Structure definitions for `struct ath10k`, `struct ath10k_vif`, `struct ath10k_sta`, `struct ath10k_peer`, WMI argument structs, feature/service bits, and hardware params are in headers or other source files.
- WoW callbacks, testmode command handling, debugfs station hooks, spectral/thermal helpers, DFS detector internals, and regulatory common code are referenced but not implemented in this chunk.
