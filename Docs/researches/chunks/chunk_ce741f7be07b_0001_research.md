# Chunk Research: chunk_ce741f7be07b_0001

Source: `sources/linux/drivers/net/wireless/ath/ath12k/wmi.c`
Line range: 1-8860

## Scope

This chunk contains the main ath12k WMI TLV implementation through most command builders, firmware service-ready parsing, capability extraction, regulatory event conversion, management/scan/event handling, and firmware stats parsing/dumping. It stops in the middle of `ath12k_probe_resp_tx_status_event()`, so later WMI event dispatch, WoW/PNO/offload commands, MLO teardown/setup tail, TPC stats, attach/connect/detach, and the remainder of probe-response status handling are outside this chunk.

## APIs And Entry Points

### TLV and transport primitives

- `ath12k_wmi_tlv_hdr()` and `ath12k_wmi_tlv_cmd_hdr()` encode WMI TLV headers.
- `ath12k_wmi_tlv_iter()`, `ath12k_wmi_tlv_parse()`, and `ath12k_wmi_tlv_parse_alloc()` validate TLV boundaries/minimum lengths and expose tag-indexed payload pointers.
- `ath12k_wmi_alloc_skb()` allocates 4-byte-aligned WMI buffers with HTC headroom and zeroed payload.
- `ath12k_wmi_cmd_send_nowait()` prepends `struct wmi_cmd_hdr` and submits over HTC; `ath12k_wmi_cmd_send()` waits for TX credits and maps crash flush to `-ESHUTDOWN`.

### Command builders

The chunk exports many command helpers that allocate WMI skbs, populate little-endian firmware command structs, append nested array/struct TLVs, call `ath12k_wmi_cmd_send()`, and free the skb only on send failure. Major groups:

- Management TX and stats: `ath12k_wmi_mgmt_send()`, `ath12k_wmi_send_stats_request_cmd()`.
- VDEV lifecycle/config: `ath12k_wmi_vdev_create()`, `ath12k_wmi_vdev_delete()`, `ath12k_wmi_vdev_stop()`, `ath12k_wmi_vdev_down()`, `ath12k_wmi_vdev_start()`, `ath12k_wmi_vdev_up()`, `ath12k_wmi_vdev_set_param_cmd()`.
- Peer lifecycle/association/block-ack: `ath12k_wmi_send_peer_create_cmd()`, `ath12k_wmi_send_peer_delete_cmd()`, `ath12k_wmi_set_peer_param()`, `ath12k_wmi_send_peer_flush_tids_cmd()`, `ath12k_wmi_peer_rx_reorder_queue_setup()`, `ath12k_wmi_rx_reord_queue_remove()`, `ath12k_wmi_send_peer_assoc_cmd()`, `ath12k_wmi_delba_send()`, `ath12k_wmi_addba_set_resp()`, `ath12k_wmi_addba_send()`, `ath12k_wmi_addba_clear_resp()`.
- PDEV/regulatory/power/thermal: `ath12k_wmi_send_pdev_set_regdomain()`, `ath12k_wmi_pdev_set_param()`, `ath12k_wmi_pdev_set_ps_mode()`, `ath12k_wmi_pdev_suspend()`, `ath12k_wmi_pdev_resume()`, `ath12k_wmi_pdev_bss_chan_info_request()`, `ath12k_wmi_send_pdev_temperature_cmd()`, country/11d helpers.
- Beacon/probe/FILS/P2P: `ath12k_wmi_send_bcn_offload_control_cmd()`, `ath12k_wmi_p2p_go_bcn_ie()`, `ath12k_wmi_bcn_tmpl()`, `ath12k_wmi_fils_discovery_tmpl()`, `ath12k_wmi_probe_resp_tmpl()`, `ath12k_wmi_fils_discovery()`.
- Scan/channel/WMM/DFS/spectral/direct-buffer: `ath12k_wmi_start_scan_init()`, `ath12k_wmi_send_scan_start_cmd()`, `ath12k_wmi_send_scan_stop_cmd()`, `ath12k_wmi_send_scan_chan_list_cmd()`, `ath12k_wmi_send_wmm_update_cmd()`, `ath12k_wmi_send_dfs_phyerr_offload_enable_cmd()`, spectral config/enable, `ath12k_wmi_pdev_dma_ring_cfg()`.
- BIOS/ACPI SAR/GEO: `ath12k_wmi_set_bios_cmd()`, `ath12k_wmi_set_bios_sar_cmd()`, `ath12k_wmi_set_bios_geo_cmd()`.
- HE/EHT spatial reuse/BSS color/TWT: TWT enable/disable, OBSS PD/SRG bitmap helpers, OBSS color config/change helpers.
- Init path: `ath12k_wmi_cmd_init()` builds resource/config/memory/band-to-MAC parameters and sends `WMI_INIT_CMDID`.

Several command builders include MLO-specific TLVs: management TX can send link-agnostic MLO metadata, VDEV create/start include MLD/partner-link parameters, peer create/assoc include MLO peer flags, MLD address, logical link indexes, partner links, EMLSR delays/timeouts, and EHT MCS arrays.

### Event parsers and handlers

The chunk handles service-ready, unified-ready, vdev/peer completions, management RX/TX completion, scan, regulatory, stats, CSA/radar, thermal, FILS, and the start of probe response TX-status events. Common pattern is TLV parse, copy/convert event payload, find `ath12k`/`arvif` under RCU or locks, mutate driver state, then complete waiters or notify mac80211/cfg80211.

Important handlers include:

- `ath12k_service_ready_event()`, `ath12k_service_ready_ext_event()`, `ath12k_service_ready_ext2_event()`.
- `ath12k_ready_event()`.
- `ath12k_peer_delete_resp_event()`, `ath12k_vdev_delete_resp_event()`, `ath12k_vdev_start_resp_event()`, `ath12k_vdev_stopped_event()`, `ath12k_vdev_install_key_compl_event()`, `ath12k_peer_assoc_conf_event()`.
- `ath12k_mgmt_rx_event()`, `ath12k_mgmt_tx_compl_event()`.
- `ath12k_scan_event()`, plus scan-state helpers.
- `ath12k_reg_11d_new_cc_event()`, `ath12k_reg_chan_list_event()`.
- `ath12k_chan_info_event()`, `ath12k_pdev_bss_chan_info_event()`.
- `ath12k_update_stats_event()`, `ath12k_pdev_ctl_failsafe_check_event()`, CSA/radar/temperature/FILS handlers.

## Control Flow

### Initialization and capability discovery

1. Firmware sends `SERVICE_READY`, which is parsed by `ath12k_service_ready_event()`.
2. Base target capabilities are copied into `ab->target_caps`, and service bitmap words are copied into `ab->wmi_ab.svc_map`.
3. `SERVICE_READY_EXT` parsing chooses a preferred hardware mode, records HW/MAC/PHY/regulatory capability TLVs, populates `ab->pdevs`, `ab->fw_pdev`, `ab->hal_reg_cap`, service extension MAC/PHY frequency metadata, and direct-buffer ring caps.
4. If firmware advertises EXT2, completion is deferred until `SERVICE_READY_EXT2`; otherwise `service_ready` is completed after EXT.
5. `SERVICE_READY_EXT2` records peer metadata version, EHT/MLD/EML caps, optional DBS/SBS ranges, direct-buffer caps, and updates `ab->wmi_ab.hw_mode_info`.
6. `ath12k_ready_event()` parses READY, stores init status, base MAC address, pktlog checksum, optional per-pdev MAC addresses, sets `ab->wmi_ready`, and completes `unified_ready`.
7. `ath12k_wmi_cmd_init()` later builds and sends the resource/memory/band-to-MAC initialization command.

### Command send path

Command helpers compute exact payload lengths, align byte arrays to 4 bytes, encode TLV headers, fill command fields with `cpu_to_le32()`/`cpu_to_le64()` or bit encoders, append array TLVs in firmware-defined order, and send over the per-pdev WMI endpoint. Most functions return allocation failure or send failure directly. On send failure they log and free the skb; on success ownership moves to HTC.

### Scan and management flow

Scan start initializes defaults, copies event-subscription/control flags, adds channel/SSID/BSSID/extra-IE/hint TLVs, and sends `WMI_START_SCAN_CMDID`. Scan events are routed by vdev id, with special handling for cancelled scans where the vdev may already be gone; state transitions are guarded by `ar->data_lock`. Management RX rewrites the skb to contain only the frame payload, fills mac80211 RX status, filters CAC/decrypt/CRC failures, handles PMF protected-bit quirks, updates beacon handling, and calls `ieee80211_rx_ni()`. Management TX completion removes the skb from `ar->txmgmt_idr`, unmaps DMA, reports ACK/no-ACK status to mac80211, and wakes waiters when pending management TX drains.

### Regulatory flow

Regulatory channel-list events are parsed from extended WMI regulatory TLVs into `struct ath12k_reg_info`. The parser validates 2/5/6 GHz rule counts, converts each firmware rule into host rules, drops bogus 6 GHz entries that firmware may include in the 5 GHz rule list, stores AP/client 6 GHz rule/domain variants, and passes valid results through `ath12k_reg_validate_reg_info()` and `ath12k_reg_handle_chan_list()`. 11d country events update `ab->new_alpha2`, reset per-radio 11d state, complete per-radio 11d scan waiters, and queue `update_11d_work`.

### Stats flow

Stats requests use `ath12k_wmi_send_stats_request_cmd()`. `ath12k_update_stats_event()` parses WMI stats TLVs into temporary lists of pdev/vdev/beacon stats or RSSI-per-chain updates, then splices them into `ar->fw_stats`, updates station RSSI fields when matching BSSID state exists, and completes `fw_stats_done`/`fw_stats_complete`. `ath12k_wmi_fw_stats_dump()` renders selected stats lists into a caller-provided text buffer under `ar->data_lock`.

## State Mutations

- `ab->target_caps`, `ab->wmi_ab.svc_map`, `ab->wmi_ab.svc_ext_info`, `ab->wmi_ab.hw_mode_info`, `ab->wmi_ab.preferred_hw_mode`, `ab->wmi_ab.sbs_lower_band_end_freq`, `ab->wmi_ab.dp_peer_meta_data_ver`.
- `ab->num_radios`, `ab->pdevs[]`, `ab->pdevs_macaddr_valid`, `ab->fw_pdev[]`, `ab->fw_pdev_count`, `ab->hal_reg_cap[]`, `ab->db_caps`, `ab->num_db_cap`, `ab->reg_info[]`, `ab->new_alpha2`, `ab->wmi_ready`, `ab->wlan_init_status`, `ab->pktlog_defs_checksum`.
- Per-radio `ar` state: scan state/channel/completions, `state_11d`, `last_wmi_vdev_start_status`, `max_allowed_tx_power`, install-key status, fw stats lists/completions, `survey[]`, management TX IDR/pending counter, beacon/CSA counters, thermal notifications.
- Per-link state: `arvif` beacon countdown, beacon TX work, BSS color collision notification, station RSSI/chain signal updates through `arsta`.

Synchronization uses completions (`service_ready`, `unified_ready`, vdev/peer/key/stats/regd/11d waiters), RCU read-side lookups, `ar->data_lock`, `ab->base_lock`, `ar->txmgmt_idr_lock`, wait queues for WMI TX credits and management TX drain, and workqueue dispatch for 11d updates.

## Dependencies

- Kernel networking/mac80211/cfg80211 APIs: `ieee80211_rx_ni()`, `ieee80211_tx_status_irqsafe()`, channel/radar/CSA/BSS color helpers, vif/station/channel structures.
- ath12k local subsystems: HTC transport (`ath12k_htc_send()`, `ath12k_htc_alloc_skb()`), MAC lookup/state helpers, regulatory validation/building, peer lookup, debug/testmode, direct-buffer ring handling, thermal handling, firmware stats cleanup.
- WMI ABI definitions, tags, command IDs, bit masks, command/event structures, and resource config types from ath12k headers, especially `wmi.h` and related core/hw/mac/reg definitions.
- Firmware behavior: TLV ordering for repeated `WMI_TAG_ARRAY_STRUCT`, service bitmaps, hardware-mode capability layout, pdev id mapping, regulatory rule ordering, MLO/EHT capability semantics, and event completion ordering.

## Risks And Edge Cases

- TLV parsing protects top-level lengths with policy minimums, but many repeated-array parsers depend on firmware TLV order rather than explicit tag differentiation. A firmware ABI reorder could silently map later arrays to wrong semantic slots.
- Some command length calculations depend on caller-provided counts (`num_partner_links`, MCS counts, SSID/BSSID/hint counts, channel count). Most paths do not visibly cap every count in this chunk, so correctness depends on upstream validation and max WMI message checks.
- `ath12k_wmi_set_bios_cmd()` logs send errors but returns `0` unconditionally, unlike the SAR/GEO variants. Callers may miss failures.
- `ath12k_wmi_send_scan_start_cmd()` appears to copy hint BSSID addresses with source/destination reversed (`ether_addr_copy(&arg->hint_bssid[i].bssid.addr[0], &hint_bssid->bssid.addr[0])`), which would leave the WMI buffer unset and mutate the input argument.
- Several event pull helpers copy pointer fields from parsed TLV memory into output structs, then free the tag table but not the skb data. This is safe only while the skb remains alive and consumers do not retain those pointers beyond handler scope.
- Regulatory parser allocates multiple rule arrays. On allocation failure after earlier arrays are allocated, this function returns without locally freeing all previously allocated rule arrays; cleanup must be provided by the caller path or this risks leaks.
- Firmware stats parsing allocates per-entry list nodes with `GFP_ATOMIC`; allocation failures are skipped, causing partial stats without a hard failure.
- Management RX mutates skb layout in place after validating `buf_len`; future users must know the skb now starts at the management frame, not the original WMI event.
- Scan and completion handlers assume vdev/pdev lookup under RCU remains valid until completions are signaled; teardown races are handled in some scan paths but remain an important cross-module contract.
- Hardware mode frequency-range derivation is limited to `MAX_RADIOS` and has explicit “more than two not supported” behavior in some SBS/DBS logic.

## Unresolved Cross-Chunk References

- `ath12k_probe_resp_tx_status_event()` begins at the end of this chunk and continues after line 8860. Its parse failure path, status handling, and caller dispatch are not visible here.
- Main WMI RX dispatch (`ath12k_wmi_op_rx()`), event switch tables, HTC service connection, attach/detach/connect functions, and many later command helpers are outside this chunk, so the exact event-to-handler mapping and lifetime of `skb` for every handler must be confirmed in the next chunk.
- Later WoW/PNO/ARP/NS/GTK/MLO/TPC helpers are referenced by shared structures, service flags, and stats state but are not covered here.
- Definitions for WMI structs, tags, command IDs, resource config defaults, `ath12k_wmi_mac_phy_get_pdev_id()`, capability bit helpers, and `ath12k_wmi_caps_ext_get_pdev_id()` are outside this file/chunk and must be checked in headers for ABI-level validation.
- Regulatory cleanup ownership for partially allocated `ath12k_reg_info` rule arrays depends on `ath12k_reg_reset_reg_info()` outside this chunk.
- The WMI command functions are exported by normal C linkage but this chunk does not show all callers; mac/reg/peer/debugfs/testmode callsites need separate per-file research to confirm preconditions.
