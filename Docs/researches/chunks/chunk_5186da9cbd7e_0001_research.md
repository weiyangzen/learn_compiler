# Chunk Research: chunk_5186da9cbd7e_0001

Source path: `sources/linux/drivers/net/wireless/ath/ath11k/wmi.c`
Line range: 1-9186

## Scope

This chunk covers the opening and main body of the ath11k WMI transport implementation. It includes TLV parsing helpers, WMI command allocation/sending helpers, most command builders used by mac80211/ath11k subsystems, service-ready capability parsing, regulatory event parsing, scan/event/stat handling, HTC service connection for WMI receive/transmit callbacks, radar simulation support, and the beginning of firmware debug-log configuration.

The chunk starts with includes and local TLV parse state structures. It ends at line 9186 inside `ath11k_wmi_fw_dbglog_cfg()`, immediately after emitting the debug-log bitmap array TLV header. The switch over `dbglog->param`, the command send, and the function close are visible just beyond this chunk and are therefore treated as a cross-chunk continuation.

## APIs And Entry Points

The visible public/non-static functions form the host-to-firmware WMI command surface for this part of ath11k:

- Generic WMI transport helpers: `ath11k_wmi_tlv_parse_alloc()`, `ath11k_wmi_alloc_skb()`, `ath11k_wmi_cmd_send()`.
- VDEV lifecycle and configuration: `ath11k_wmi_vdev_create()`, `ath11k_wmi_vdev_delete()`, `ath11k_wmi_vdev_stop()`, `ath11k_wmi_vdev_down()`, `ath11k_wmi_vdev_start()`, `ath11k_wmi_vdev_up()`, `ath11k_wmi_vdev_set_param_cmd()`, `ath11k_wmi_vdev_install_key()`, spectral configure/enable helpers, TPC power, FILS/probe/beacon template helpers, and BSS color/OBSS commands.
- Peer commands: peer create/delete/set-param, peer flush TIDs, RX reorder setup/remove, peer association complete, ADDBA/DELBA helpers, peer pktlog filter, and CFR capture configuration.
- PDEV/SOC commands: set regdomain, set pdev param, power-save mode, suspend/resume, BSS channel info request, force firmware hang, stats request, temperature request, DFS phyerr offload enable, pktlog enable/disable, init/current country, thermal mitigation, 11d scan start/stop, LRO configuration, hardware mode setting, WMI init command construction, and DMA ring configuration.
- TWT commands: default TWT parameter fill, enable/disable, add/delete/pause/resume dialog.
- Wait and init synchronization: `ath11k_wmi_wait_for_service_ready()`, `ath11k_wmi_wait_for_unified_ready()`, `ath11k_wmi_cmd_init()`.
- Debug/test commands: `ath11k_wmi_simulate_radar()` and the first part of `ath11k_wmi_fw_dbglog_cfg()`.

Static entry points in this chunk are equally important because they are registered as HTC callbacks or dispatched from WMI events:

- `ath11k_wmi_tlv_op_rx()` is the central WMI event dispatcher for received HTC frames.
- `ath11k_wmi_htc_tx_complete()` and `ath11k_wmi_op_ep_tx_credits()` wake WMI send waiters.
- `ath11k_connect_pdev_htc_service()` connects each WMI HTC service endpoint and installs those callbacks.
- Event handlers cover service-ready, ready, regulatory channel list, peer/vdev completions, beacon status, management RX/TX completion, scan state, roam, channel survey, key install completion, service availability, stats, CSA, DFS radar, temperature, FILS, probe response status, WOW wakeup, 11d country change, peer power-save state, GTK offload status, P2P NoA, and CFR capture.

## Core TLV And Send Flow

The low-level parse path is:

1. `ath11k_wmi_tlv_iter()` walks a byte buffer as WMI TLVs, checking each TLV header is present, the TLV payload length fits inside the remaining buffer, and any known tag satisfies the minimum length in `wmi_tlv_policies`.
2. A caller-provided iterator consumes each tag. `ath11k_wmi_tlv_parse()` uses `ath11k_wmi_tlv_iter_parse()` to build a tag-indexed table, while complex events use custom iterators to preserve repeated-array ordering.
3. `ath11k_wmi_tlv_parse_alloc()` allocates a `WMI_TAG_MAX` table, parses `skb->data`, and returns either the table or an error pointer.

The command send path is:

1. Command helpers compute a payload size, usually including fixed command structs plus one or more array TLVs rounded to 32-bit alignment.
2. `ath11k_wmi_alloc_skb()` allocates via `ath11k_htc_alloc_skb()`, reserves `WMI_SKB_HEADROOM`, zeroes the rounded length, and warns if the data pointer is not 4-byte aligned.
3. Command helpers populate `tlv_header` fields using `FIELD_PREP(WMI_TLV_TAG, ...)` and `FIELD_PREP(WMI_TLV_LEN, ...)`, fill firmware command fields, and append nested TLVs where needed.
4. `ath11k_wmi_cmd_send()` pushes a `wmi_cmd_hdr` through `ath11k_wmi_cmd_send_nowait()` and waits on either WMI credit flow (`wmi_ab->tx_credits_wq`, retrying `-EAGAIN`) or CE descriptor availability (`wmi->tx_ce_desc_wq`, retrying `-ENOBUFS`), with crash-flush remapping to `-ESHUTDOWN`.
5. On send failure, most helpers warn and free the skb. On success, skb ownership transfers to HTC.

## Command Construction Coverage

VDEV commands encode interface lifecycle and per-interface data. Creation sends vdev type/subtype, PDEV ID, MBSSID flags, MAC address, and supported TX/RX streams for 2 GHz and 5 GHz. Start/restart builds a `wmi_channel`, handles HE/VHT/HT/channel/DFS flags, hidden SSID, PMF, LDPC, and hardware crypto disabled flags. `ath11k_wmi_vdev_up()` merges explicit nontransmitted BSSID parameters with `ieee80211_bss_conf` data for station MBSSID cases.

Peer commands map ath11k/mac80211 peer state into WMI peer records. `ath11k_wmi_copy_peer_flags()` derives WMI peer flags for QoS, APSD, HT/VHT/HE, bandwidth, STBC, LDPC, TWT requester/responder, authorization and handshake requirements, safe mode, and PMF. `ath11k_wmi_send_peer_assoc_cmd()` emits legacy rates, HT rates, VHT MCS, and a variable count of HE MCS rate sets.

Scan commands initialize default dwell/rest/probe values in `ath11k_wmi_start_scan_init()`, then `ath11k_wmi_send_scan_start_cmd()` emits arrays for channel list, SSID list, BSSID list, extra IEs, short-SSID hints, and BSSID hints. `ath11k_wmi_send_scan_chan_list_cmd()` chunks the regulatory channel list based on `wmi_ab->max_msg_len[ar->pdev_idx]`, appending to firmware state after the first send.

Template and offload commands in this range include management TX with optional CFR capture TX params, beacon templates with CSA/MBSSID/EMA metadata, P2P GO beacon IE, FILS discovery templates, probe response templates, beacon offload control, FILS discovery enable, GTK-related event handling, and P2P NoA event handling.

Regulatory and country commands include setting initial/current country, setting pdev regdomain, handling 11d country scan start/stop, and parsing legacy and extended regulatory channel-list events. Extended regulatory parsing covers 2 GHz, 5 GHz, AP 6 GHz rules, and client 6 GHz rules for LPI, standard-power, and very-low-power AP types.

TWT and HE spatial reuse commands include TWT enable/disable and dialog operations, OBSS PD spatial reuse, SRG and non-SRG BSS-color/partial-BSSID enable bitmaps, OBSS color collision detection config, and BSS color change enable.

Diagnostics and debug-style commands include pktlog enable/disable/filtering, firmware hang trigger, unit-test command emission for radar simulation, DMA ring config for direct-buffer modules, LRO seed/config generation, spectral scan config/enable, peer CFR capture config, and the visible beginning of firmware debug-log config.

## Event Dispatch And Control Flow

`ath11k_wmi_tlv_op_rx()` owns received WMI skb dispatch. It reads the WMI command/event ID from the command header, traces it, pulls the header, and switches on the WMI event ID. All non-management-RX events fall through to a common `dev_kfree_skb(skb)` path after handling. `ath11k_mgmt_rx_event()` is special: it takes ownership of the skb, either frees it on error/drop or passes it into `ieee80211_rx_ni()`.

Service-ready flow:

- `WMI_SERVICE_READY_EVENTID` copies target capability fields and service bitmap into `ab->target_caps` and `ab->wmi_ab.svc_map`.
- `WMI_SERVICE_READY_EXT_EVENTID` parses hardware mode capabilities, MAC/PHY capabilities, HAL regulatory capabilities, and optionally DMA ring capabilities. It selects `ab->wmi_ab.preferred_hw_mode`, fills `ab->pdevs[]`, `ab->hal_reg_cap[]`, `ab->target_pdev_ids[]`, `ab->num_radios`, and allocates `ab->reg_info_store` if needed.
- If firmware advertises `WMI_TLV_SERVICE_EXT2_MSG`, service-ready completion is delayed until `WMI_SERVICE_READY_EXT2_EVENTID`; otherwise EXT completes `ab->wmi_ab.service_ready`.
- `WMI_READY_EVENTID` copies base MAC/pktlog checksum and optional per-PDEV MAC addresses, then completes `ab->wmi_ab.unified_ready`.

Operational event flow:

- VDEV/peer/key association completions resolve `vdev_setup_done`, `vdev_delete_done`, `peer_delete_done`, `peer_assoc_done`, or `install_key_done`, usually after resolving a vdev ID to `struct ath11k *` under RCU.
- Scan events update `ar->scan.state`, complete `ar->scan.started` or `ar->scan.on_channel`, clear/update `ar->scan_channel`, and call `__ath11k_mac_scan_finish()` on completion/dequeue/start failure.
- Management TX completion removes an skb from `ar->txmgmt_idr`, unmaps DMA, sets mac80211 TX status/ACK signal, calls `ieee80211_tx_status_irqsafe()`, decrements `ar->num_pending_mgmt_tx`, and wakes `txmgmt_empty_waitq` when empty.
- Management RX parses WMI RX metadata, reshapes the skb to the frame payload, byte-swaps through CE helper, computes mac80211 RX status, filters CAC/decrypt/key/cache/CRC errors, handles protected management flags, notifies beacon handling, and injects to mac80211.
- Regulatory events allocate `cur_regulatory_info`, parse rules, call `ath11k_reg_handle_chan_list()`, then free/reset rule storage on failure.
- Stats events build temporary `ath11k_fw_stats` lists from WMI pdev/vdev/beacon/RSSI payloads, splice them into `ar->fw_stats` or hand them to debugfs processing, and complete `fw_stats_done`/`fw_stats_complete`.
- DFS radar, CSA switch count, OBSS color collision, GTK rekey, P2P NoA, CFR capture, thermal, FILS, probe-response TX status, WOW wakeup, and 11d new-country events bridge firmware notifications into mac80211/cfg80211 or ath11k subsystem callbacks.

## State And Data Effects

Global/base state updated in this chunk includes:

- `ab->wmi_ab.svc_map`, `service_ready`, `unified_ready`, WMI endpoint IDs, per-endpoint max message length, preferred hardware mode, WLAN resource config, memory chunks, WMI tx waitqueues, and service-ready completions.
- `ab->target_caps`, `ab->target_pdev_ids[]`, `ab->target_pdev_count`, `ab->pdevs[]`, `ab->num_radios`, `ab->hal_reg_cap[]`, `ab->reg_info_store`, `ab->db_caps`, `ab->num_db_cap`, `ab->mac_addr`, `ab->pktlog_defs_checksum`, `ab->pdevs_macaddr_valid`, `ab->new_alpha2`, and `ab->wow.wakeup_completed`.
- `ab->workqueue` is used for beacon TX work and 11d country update work.

Per-radio/per-vif/per-station state updated in this chunk includes:

- `ar->twt_enabled`, scan state fields, `scan_channel`, `last_wmi_vdev_start_status`, `max_allowed_tx_power`, `install_key_status`, survey data, firmware stats lists/completions, `state_11d`, `completed_11d_scan`, TX-management IDR/pending counters, and `ps_timekeeper_enable` traced peer power-save duration data.
- `arvif->bcn_tx_work`, `arvif->rekey_data.replay_ctr`, and P2P NoA data via `ath11k_p2p_noa_update_by_vdev_id()`.
- `arsta->chain_signal[]`, `arsta->rssi_beacon`, peer power-save state/validity/start/duration timestamps.

Memory ownership is mixed:

- Command skb ownership transfers to HTC on successful `ath11k_wmi_cmd_send()`, while callers free on failed sends.
- TLV parse tables from `ath11k_wmi_tlv_parse_alloc()` must be freed with `kfree(tb)`.
- Regulatory rule arrays are allocated per event and must be released with `ath11k_reg_reset_info()` on failure or by downstream regulatory handling on success.
- Firmware stats are accumulated in temporary lists, then either spliced into persistent `ar->fw_stats` lists or freed via `ath11k_fw_stats_free()`.
- `ath11k_mgmt_rx_event()` consumes its skb rather than allowing dispatcher cleanup.

Synchronization visible in this range includes RCU for active pdev/vdev/peer lookups, `ab->base_lock` for peer and country state, `ar->data_lock` for scan/stats/survey and peer power-save state, `ar->txmgmt_idr_lock` for management TX IDR access, completions for command/event rendezvous, waitqueues for WMI flow control and TX management draining, and workqueue dispatch for deferred operations.

## Dependencies

This chunk depends on Linux kernel networking and driver infrastructure:

- Kernel APIs: skbuff, completion, wait queues, IDR, spinlocks, RCU, workqueues, DMA mapping, random bytes, endian helpers, `FIELD_PREP`/`FIELD_GET`, list APIs, `scnprintf`, `WARN_ON_ONCE`, and allocation helpers.
- mac80211/cfg80211 APIs: `ieee80211_rx_ni()`, `ieee80211_tx_status_irqsafe()`, `ieee80211_ready_on_channel()`, `ieee80211_report_low_ack()`, `ieee80211_obss_color_collision_notify()`, `ieee80211_csa_finish()`, `ieee80211_radar_detected()`, `ieee80211_gtk_rekey_notify()`, channel/frequency helpers, RX/TX status structs, and STA lookup.
- ath11k local headers and modules: `core.h`, `debug.h`, `mac.h`, `hw.h`, `peer.h`, `testmode.h`, `p2p.h`, plus WMI structs/constants that are declared outside this `.c` file.
- ath11k subsystem callbacks: HTC send/connect (`ath11k_htc_send()`, `ath11k_htc_alloc_skb()`, `ath11k_htc_connect_service()`), CE byte swapping, mac lookup and scan/beacon helpers, regulatory conversion/handling/reset helpers, debugfs firmware stats processing, thermal event delivery, direct-buffer release, testmode WMI event delivery, P2P NoA update, CFR capture processing, and tracepoints.
- Hardware parameter hooks in `ab->hw_params`, especially `credit_flow`, `support_off_channel_tx`, `single_pdev_only`, `max_radios`, and `hw_ops->wmi_init_config()`.

## Risks And Invariants

TLV correctness is the core invariant. Every command payload must have exact firmware ABI struct layout, TLV tag, TLV length, alignment, and nested-array ordering. Many helpers perform manual pointer arithmetic; incorrect lengths can corrupt later TLVs or cause firmware to reject commands.

The parser validates top-level TLV length and minimum known-tag sizes, but repeated arrays are often validated by custom iterators that rely on expected tag order. Service-ready EXT parsing in particular treats successive `WMI_TAG_ARRAY_STRUCT` payloads positionally: hardware mode caps, MAC/PHY caps, ext HAL reg caps, chainmask combo, chainmask cap, OEM DMA caps, then DMA ring caps. Firmware ordering changes would break interpretation.

Most event parsers use `GFP_ATOMIC` and run from HTC receive context. Blocking operations must be avoided there; workqueue/completion handoff is used where needed.

Resource cleanup is error-sensitive. For example, `ath11k_service_ready_ext_event()` frees direct-buffer caps on parse error, but the visible error path does not free `svc_rdy_ext.mac_phy_caps` if it was allocated before a later parse failure. Regulatory extended parsing performs many allocations and relies on `ath11k_reg_reset_info()` through the caller for cleanup on failures.

SKB ownership differs by event. `ath11k_wmi_tlv_op_rx()` normally frees the skb after dispatch, but `WMI_MGMT_RX_EVENTID` returns immediately because `ath11k_mgmt_rx_event()` owns the skb. Any new event added to this switch must match the correct ownership pattern.

Locking order matters: peer lookups often take RCU then `ab->base_lock`; scan/stats/survey updates take `ar->data_lock`; management TX completion takes `ar->txmgmt_idr_lock` before reporting to mac80211. Calling paths that already hold these locks must avoid re-entering WMI handlers in incompatible contexts.

Several array/count fields trust caller-provided parameter structs. Scan start, peer association, TPC power, channel list, thermal levels, and debug/test commands derive allocation sizes from counts and then write loops. Their safety depends on upstream bounds matching the fixed arrays in the parameter structs and firmware ABI limits.

The visible `ath11k_wmi_send_scan_start_cmd()` BSSID-hint copy appears direction-sensitive: the call copies from `hint_bssid->bssid.addr` into `params->hint_bssid[i].bssid.addr`, even though the command buffer is being populated. That is a local risk to verify against adjacent history or later fixes before changing behavior.

`ath11k_pull_reg_chan_list_update_ev()` logs `reg_info->status_code` before assigning it from firmware status, so the debug line may report stale zero-initialized status rather than event status. The same pattern appears in the extended regulatory parser.

Hardware-mode selection indexes `ath11k_hw_mode_pri_map[mode]` and `[pref]` using firmware-provided or stored enum values. Correctness depends on those values being within the map bounds and `preferred_hw_mode` initially being `WMI_HOST_HW_MODE_MAX`.

Management RX status handling assumes valid WMI channel/frequency metadata. Invalid channels trigger `WARN_ON_ONCE(1)` and drop the skb. Protected-frame flag rewriting intentionally preserves robust/PMF behavior; accidental changes could affect security semantics.

Command send retry only waits while the immediate send error is `-EAGAIN` or `-ENOBUFS`. Other transport errors return directly. Callers generally free the skb after a nonzero return, so `ath11k_wmi_cmd_send_nowait()` must leave the skb in a valid caller-owned state on failure; it currently pulls the pushed command header on `ath11k_htc_send()` failure.

## Unresolved Cross-Chunk References

- `ath11k_wmi_fw_dbglog_cfg()` starts at line 9166 and continues past line 9186. The remainder sends `WMI_DBGLOG_CFG_CMDID`, clears bitmap state for module bitmap parameters, handles invalid debug-log params, and returns/logs the result outside this chunk.
- Lines after 9186 also contain the public WMI attach/connect/detach functions, WOW host wakeup/configuration helpers, PNO generation/configuration, ARP/NS offload, GTK rekey offload command builders, BIOS SAR/GEO table commands, station keepalive, and `ath11k_wmi_supports_6ghz_cc_ext()`.
- WMI struct definitions, command IDs, tags, service bits, and constants are declared outside this file, primarily in ath11k WMI headers. This chunk cannot validate their numeric ABI values.
- `ath11k_reg_handle_chan_list()` ownership of successfully parsed regulatory rule arrays is outside this chunk. The visible caller frees only the `cur_regulatory_info` wrapper on success.
- `ath11k_mac_*`, `ath11k_peer_*`, `ath11k_debugfs_*`, `ath11k_dbring_*`, `ath11k_process_cfr_capture_event()`, `ath11k_tm_wmi_event()`, and `ath11k_thermal_event_temperature()` implement downstream behavior but are not defined here.
- The paired receive/transmit setup after `ath11k_connect_pdev_htc_service()` is incomplete in this chunk because `ath11k_wmi_connect()`, `ath11k_wmi_pdev_attach()`, `ath11k_wmi_attach()`, and detach helpers are all below the requested line range.
- Firmware event sequencing assumptions, especially service-ready EXT/EXT2 ordering and repeated-array order inside service-ready EXT, are visible here but can only be confirmed against firmware interface documentation or WMI header comments outside this chunk.
