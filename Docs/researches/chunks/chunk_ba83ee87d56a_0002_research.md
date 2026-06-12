# Chunk Research: chunk_ba83ee87d56a_0002

Source path: `sources/linux/drivers/net/wireless/ath/ath12k/wmi.c`
Line range: 8861-11314

## Scope

This chunk covers the tail of the offloaded probe-response TX status event handler, a large block of WMI event handlers and event parsers, the central WMI RX dispatcher, WMI/HTC attach and connect helpers, and several command builders for unit-test radar simulation, TPC stats, hardware data filtering, WoW, GTK rekey offload, STA keepalive, MLO, 6 GHz TPC power, and MLO link active control.

Most code in this range either parses firmware-originated WMI TLVs from an RX `sk_buff` or constructs firmware-bound TLV command buffers with `ath12k_wmi_alloc_skb()`, endian conversion helpers, and `ath12k_wmi_cmd_send()`. The chunk is not a standalone subsystem: it depends heavily on WMI tag/cmd/event definitions, ath12k MAC object lookup helpers, completions initialized elsewhere, and event/request state owned by neighboring code.

## APIs And Entry Points

- Event handlers visible in this chunk:
  - `ath12k_wmi_p2p_noa_event()` parses `WMI_TAG_P2P_NOA_EVENT` and `WMI_TAG_P2P_NOA_INFO`, looks up `struct ath12k` by vdev id under RCU, and forwards NoA data to `ath12k_p2p_noa_update_by_vdev_id()`.
  - `ath12k_rfkill_state_change_event()` parses `WMI_TAG_RFKILL_EVENT`, updates `ab->rfkill_radio_on` under `ab->base_lock`, and queues `ab->rfkill_work`.
  - `ath12k_wmi_diag_event()` emits raw diagnostic payloads through `trace_ath12k_wmi_diag()`.
  - `ath12k_wmi_twt_enable_event()` and `ath12k_wmi_twt_disable_event()` parse TWT completion events and log pdev/status.
  - `ath12k_wmi_event_wow_wakeup_host()` iterates WoW wakeup event TLVs and completes `ab->wow.wakeup_completed`.
  - `ath12k_wmi_gtk_offload_status_event()` parses GTK offload status, finds the link vif by vdev id, updates replay-counter state, converts the counter to big endian, and calls `ieee80211_gtk_rekey_notify()`.
  - `ath12k_wmi_event_mlo_setup_complete()` parses MLO setup status, finds an `ar` by pdev id, stores `ar->mlo_setup_status`, and completes `ar->mlo_setup_done`.
  - `ath12k_wmi_event_teardown_complete()` validates and frees the MLO teardown complete event but otherwise ignores its contents.
  - `ath12k_wmi_process_tpc_stats()` is active only under `CONFIG_ATH12K_DEBUGFS`; it parses HALPHY control path/TPC stats event sequences into `ar->debug.tpc_stats`.
  - `ath12k_wmi_rssi_dbm_conversion_params_info_event()` parses RSSI/noise-floor conversion data and updates `ar->rssi_info`.
- RX dispatcher:
  - `ath12k_wmi_op_rx()` strips the WMI command header, switches on `enum wmi_tlv_event_id`, calls the matching handler, and frees the skb except for `WMI_MGMT_RX_EVENTID`, where `ath12k_mgmt_rx_event()` takes skb ownership.
  - The dispatcher also routes UTF events to testmode segmented or unsegmented handlers based on `ATH12K_FLAG_FTM_SEGMENTED`, ignores some unsupported/frequent events, and logs unknown event IDs.
- WMI/HTC setup:
  - `ath12k_connect_pdev_htc_service()` connects one WMI control HTC service endpoint, installs WMI HTC endpoint callbacks, and records endpoint id plus max message length in `ab->wmi_ab`.
  - `ath12k_wmi_connect()` loops over `ab->htc.wmi_ep_count` and calls the pdev HTC connector.
  - `ath12k_wmi_pdev_attach()`, `ath12k_wmi_attach()`, `ath12k_wmi_detach()`, and the local `ath12k_wmi_pdev_detach()` initialize or tear down minimal WMI pdev/base state and completions.
- Command builders exported from this chunk include:
  - `ath12k_wmi_simulate_radar()` via private `ath12k_wmi_send_unit_test_cmd()`.
  - `ath12k_wmi_send_tpc_stats_request()`.
  - `ath12k_wmi_hw_data_filter_cmd()`.
  - WoW commands: `ath12k_wmi_wow_host_wakeup_ind()`, `ath12k_wmi_wow_enable()`, `ath12k_wmi_wow_add_wakeup_event()`, `ath12k_wmi_wow_add_pattern()`, `ath12k_wmi_wow_del_pattern()`, and `ath12k_wmi_wow_config_pno()`.
  - Offload/keepalive commands: `ath12k_wmi_arp_ns_offload()`, `ath12k_wmi_gtk_rekey_offload()`, `ath12k_wmi_gtk_rekey_getinfo()`, and `ath12k_wmi_sta_keepalive()`.
  - MLO/regulatory commands: `ath12k_wmi_mlo_setup()`, `ath12k_wmi_mlo_ready()`, `ath12k_wmi_mlo_teardown()`, `ath12k_wmi_supports_6ghz_cc_ext()`, `ath12k_wmi_send_vdev_set_tpc_power()`, and `ath12k_wmi_send_mlo_link_set_active_cmd()`.

## Control Flow

Incoming WMI RX flow starts at `ath12k_wmi_op_rx()`: it reads `cmd_id` from the WMI header, pulls the header from the skb, dispatches by event id, and then frees the skb unless a handler explicitly takes ownership. Many handlers allocate a TLV pointer table with `ath12k_wmi_tlv_parse_alloc(..., GFP_ATOMIC)`, validate required tags, convert little-endian firmware fields, update driver state or complete waiters, and free the table before return.

TPC stats event processing is a multi-event state machine guarded by `ar->data_lock` and `CONFIG_ATH12K_DEBUGFS`. The first event in a sequence must have `event_count == 0` and allocates `ar->debug.tpc_stats`; later events must increment by one. Nested TLV parsing records fixed config data, allocates arrays for regulatory power, rate arrays, and CTL power table metadata, then copies subsequent array TLVs into those allocated buffers. `end_of_event` completes `ar->debug.tpc_complete`.

RSSI dbm conversion processing first validates the fixed-param TLV at the start of the skb and extracts a pdev id. If the pdev is active, a second TLV iteration parses sub-TLVs. Noise-floor bytes are unpacked from signed little-endian 32-bit values into a 2D chain/subband array, the minimum active-chain/subband NF is selected according to current bandwidth, and `ath12k_wmi_update_rssi_offsets()` recomputes `noise_floor = min_nf_dbm + temp_offset` under `ar->data_lock`.

Outgoing command flow is consistent across the chunk: calculate exact TLV buffer length, allocate skb from `ar->wmi->wmi_ab` or `&ab->wmi_ab`, fill a fixed command TLV, append any array TLVs, log a debug line, and call `ath12k_wmi_cmd_send()`. On send failure, the skb is freed locally. On success, ownership transfers to lower WMI/HTC layers.

MLO link active command construction has mode-dependent control flow. It rejects requests with neither vdev bitmap nor link entries, derives the number of link-number entries and active/inactive vdev bitmap words from `force_mode`, builds a sequence of array TLVs, optionally sets `CRTL_F_DYNC_FORCE_LINK_NUM`, appends two empty IEEE link-id bitmap TLVs, fills disallowed-mode bitmap entries, and sends through WMI pdev 0.

## State And Data Effects

- `ab->rfkill_radio_on` is updated under `ab->base_lock`; `ab->rfkill_work` is queued after the lock is released.
- `ab->wow.wakeup_completed` is completed after successful WoW wakeup-host TLV parsing.
- `arvif->rekey_data.replay_ctr` is updated from GTK status events, and mac80211 is notified with a big-endian replay counter.
- `ar->mlo_setup_status` and `ar->mlo_setup_done` synchronize MLO setup command completion.
- `ar->debug.tpc_stats`, `ar->debug.tpc_request`, and `ar->debug.tpc_complete` coordinate debugfs TPC statistics collection. `ath12k_wmi_free_tpc_stats_mem()` frees nested arrays and resets `ar->debug.tpc_stats`.
- `ar->rssi_info.temp_offset`, `min_nf_dbm`, and `noise_floor` are updated under `ar->data_lock`.
- WMI attach/connect code mutates `ab->wmi_ab.ab`, `preferred_hw_mode`, completions, per-pdev WMI backpointers, endpoint ids, and max message lengths.
- Command builders do not usually mutate local driver state directly. They serialize state supplied by callers into firmware commands, including vdev ids, pdev ids, WoW patterns, PNO SSIDs/channels, ARP/NS tuples, GTK keys, keepalive ARP parameters, MLO partner links, TPC channel powers, and active-link policy bitmaps.

## Dependencies

- TLV parsing and building helpers: `ath12k_wmi_tlv_parse_alloc()`, `ath12k_wmi_tlv_iter()`, `ath12k_wmi_tlv_cmd_hdr()`, `ath12k_wmi_tlv_hdr()`, `ath12k_wmi_alloc_skb()`, and `ath12k_wmi_cmd_send()`.
- Object lookup and MAC integration: `ath12k_mac_get_ar_by_vdev_id()`, `ath12k_mac_get_arvif_by_vdev_id()`, `ath12k_mac_get_ar_by_pdev_id()`, `ath12k_mac_get_target_pdev_id()`, `ath12k_pdev_get_noise_floor()`, and `ath12k_p2p_noa_update_by_vdev_id()`.
- Kernel synchronization and memory primitives: RCU read-side sections, `spin_lock_bh()`, completions, workqueues, `kzalloc()`, `kzalloc_obj()`, `kfree()`, `dev_kfree_skb()`, `skb_pull()`, and `test_bit()`.
- Wireless stack callbacks and data helpers: `ieee80211_gtk_rekey_notify()`, `ether_addr_copy()`, `is_zero_ether_addr()`, `BIT()`, endian helpers, and debug/trace helpers.
- HTC dependencies: `ath12k_htc_connect_service()`, WMI control service ids, and endpoint callback functions `ath12k_wmi_htc_tx_complete()`, `ath12k_wmi_op_ep_tx_credits()`, and `ath12k_wmi_op_rx()`.
- Many WMI structs, tags, command ids, event ids, enum values, constants, and bit masks are declared outside this chunk, likely in local ath12k WMI headers and neighboring source sections.

## Risks And Invariants

- skb ownership is a central invariant in `ath12k_wmi_op_rx()`: every normal path frees the skb at `out`, while `WMI_MGMT_RX_EVENTID` must return immediately because its handler owns the skb. Adding handlers with special ownership would need the same explicit treatment.
- The chunk assumes firmware TLV lengths and caller-provided counts are sane in several command builders. For example, WoW bitmap pattern copies use `pattern_len` directly into fixed arrays, PNO uses `pno->a_networks[0]` for channel metadata, ARP/NS offload indexes caller arrays by IPv4/IPv6 counts, and MLO/TPC builders multiply counts into buffer lengths without local upper-bound checks visible here.
- `ath12k_wmi_connect()` ignores the return value from each `ath12k_connect_pdev_htc_service()` call and returns 0 if `wmi_ep_count` is not too large, so partial HTC service connect failure is not propagated in this visible code.
- `ath12k_wmi_event_mlo_setup_complete()` compares `pdev_id > ab->num_radios`; if pdev ids are zero-based and `num_radios` is a count, `pdev_id == ab->num_radios` still enters the lookup loop and simply fails later. This is probably harmless but is a boundary convention to verify with adjacent MLO code.
- TPC stats allocation is event-sequence-sensitive. Out-of-order events, duplicate event 0, missing metadata TLVs before array TLVs, or timeouts cause warnings and may free accumulated state. All TPC state mutation expects `ar->data_lock` to be held.
- TPC array size validation multiplies firmware-provided dimensions into `u32 total_size`; overflow before comparison is possible unless dimensions are bounded by firmware contract elsewhere.
- RSSI parsing falls back to one 20 MHz segment for unknown bandwidth, preserving an update rather than rejecting the event. That choice affects noise-floor state if firmware reports a new/invalid bandwidth enum.
- Several commands use pdev id conventions that differ by path: TPC event lookup adds 1 to firmware pdev id, while TPC request sends `ath12k_mac_get_target_pdev_id(ar)` and MLO commands use `ar->pdev->pdev_id`. Cross-path pdev-id mapping must remain consistent.
- `ath12k_wmi_send_mlo_link_set_active_cmd()` validates only `num_disallow_mode_comb` against its local array size. Bounds for `num_link_entry`, `num_vdev_bitmap`, and `num_inactive_vdev_bitmap` are not visible in this chunk.
- Many command functions return raw `ath12k_wmi_cmd_send()` errors and free the skb on failure. Callers must not reuse the skb or assume state changed if a send fails.

## Unresolved Cross-Chunk References

- The beginning of `ath12k_probe_resp_tx_status_event()` is above line 8861; only its parse failure, tag fetch, status warning, and cleanup tail are visible here.
- Most event handlers called by `ath12k_wmi_op_rx()` are defined outside this range, including service ready, regulatory, peer/vdev, scan, management, channel info, stats, DFS radar, delete response, 11d, OBSS color collision, and testmode event handlers.
- WMI struct definitions, tag values, event ids, command ids, bit fields, and argument struct bounds are not visible here, so the exact firmware ABI sizes and array capacities must be verified in headers.
- Callers of exported command APIs are outside this chunk. In particular, it is not visible whether they validate pattern lengths, PNO network counts, ARP/NS tuple counts, MLO entry counts, TPC power levels, or WoW wakeup event enum ranges before entering these builders.
- Initialization of `ab->wow.wakeup_completed`, `ab->rfkill_work`, `ar->mlo_setup_done`, `ar->debug.tpc_complete`, and `ar->debug.tpc_request` is outside the range.
- `ath12k_wmi_free_dbring_caps()` and any WMI db-ring capability allocation/freeing logic are outside this chunk.
- The file continues after line 11314, so later WMI command builders or helpers may share conventions or additional validation not visible in this requested slice.
