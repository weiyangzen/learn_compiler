## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_ioctl.c`
- Purpose: STA-side control/IOCTL helpers for multicast filtering, BSS selection/association, host sleep, power/rate/tx-power settings, IE/key management, register/EEPROM access, remain-on-channel, and assorted firmware queries.
- Important symbols/configuration: `disconnect_on_suspend` module param; `mwifiex_bss_start()` is the main connect/join path; `mwifiex_set_hs_params()/mwifiex_enable_hs()/mwifiex_cancel_hs()` drive host-sleep; `mwifiex_set_tx_power()`, `mwifiex_drv_set_power()`, `mwifiex_drv_get_data_rate()` are core runtime controls; `mwifiex_set_gen_ie_helper()` multiplexes WPA/WAPI/WPS/generic IEs; `mwifiex_sec_ioctl_set_wep_key()/..._set_wpa_key()/..._set_wapi_key()` map cfg80211-style key requests to firmware commands.
- Dependencies: heavily centered on `mwifiex_send_cmd()` plus cfg80211 BSS/IE APIs, firmware blobs via `request_firmware()`, and shared driver state in `struct mwifiex_private/adapter`. Regulatory path ties `mwifiex_process_country_ie()` to `HostCmd_CMD_802_11D_DOMAIN_INFO` and power-table download.
- Integration role: this is the bridge from cfg80211/user-triggered operations into firmware HostCmd transactions and local driver state mutation before/after those transactions.
- Risks: `mwifiex_fill_new_bss_desc()` assumes `bss->ies` is present after RCU dereference; `mwifiex_set_wps_ie()` allocates a new buffer on every nonzero set without freeing an old one first; `mwifiex_sec_ioctl_set_wpa_key()` has `remove_key` permanently false despite the comment about disabling keys; several helpers return plain `-1` instead of specific errno; generic-IE packing silently drops exact-fit/full-buffer cases because of `<` rather than `<=`.
- Study notes: track how `curr_pkt_filter`, `sec_info`, `hs_cfg`, and `attempted_bss_desc` evolve around `mwifiex_send_cmd()`. The association path also couples regulatory IE parsing, band selection, and 11h closed-channel checks.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_rx.c`
- Purpose: STA RX fast path, from RxPD validation through Ethernet/SNAP reconstruction, gratuitous ARP/NA filtering, TDLS action extraction, rate histogram updates, and 11n reorder dispatch.
- Important symbols/configuration: `mwifiex_discard_gratuitous_arp()` filters ARP replies/requests with identical IPv4 src/dst and IPv6 neighbour advertisements with identical IPv6 src/dst when `priv->hs2_enabled`; `mwifiex_process_rx_packet()` converts firmware SNAP frames into Ethernet II when possible; `mwifiex_process_sta_rx_packet()` decides mgmt handling vs direct delivery vs reorder path.
- Dependencies: depends on RxPD layout, shared mgmt parser `mwifiex_process_mgmt_packet()`, TDLS support via `mwifiex_process_tdls_action_frame()`, reorder engine `mwifiex_11n_rx_reorder_pkt()`, and hist/rate utilities.
- Integration role: primary STA ingress path underneath generic `mwifiex_handle_rx_packet()`.
- Risks: parsing trusts RX metadata after only length/offset checks; the non-11n/direct-delivery condition is dense and easy to misread; TDLS peer signal and sequence updates happen opportunistically and could be easy to desynchronize if flags are wrong.
- Study notes: watch the distinction between `rx_pkt_hdr->eth803_hdr` before `skb_pull()` and the final skb contents after header chopping.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/sta_tx.c`
- Purpose: STA TX descriptor construction and null-data power-save signaling.
- Important symbols/configuration: `mwifiex_process_sta_txpd()` fills `struct txpd` with BSS identity, packet length/offset, priority, per-priority tx control, tx-status request flags, TDLS flag, and PPS/UAPSD last-packet indication; `mwifiex_send_null_packet()` builds a minimal TxPD-only frame; `mwifiex_check_last_packet_indication()` decides whether a last/null packet can be sent based on WMM queues and pending commands.
- Dependencies: uses `MWIFIEX_SKB_TXCB`, WMM delay computation, interface-specific `host_to_card`, and shared power-save flags like `pps_uapsd_mode`, `tx_lock_flag`, `sleep_period`.
- Integration role: STA-specific TXPD preparation under generic `mwifiex_process_tx()`, and part of firmware power-save handshake.
- Risks: NULL packet handling is tightly coupled to `data_sent`, port readiness, and `tx_lock_flag`; any mismatch can wedge traffic. Pad/alignment math assumes pre-reserved headroom is correct.
- Study notes: compare with `uap_txrx.c`’s `mwifiex_process_uap_txpd()`; fields are similar but not identical.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/tdls.c`
- Purpose: TDLS control plane and peer-state management, including frame construction/parsing, queued-packet hold/restore, auto-TDLS heuristics, and firmware TDLS config commands.
- Important symbols/configuration: `mwifiex_send_tdls_data_frame()` and `mwifiex_send_tdls_action_frame()` build encapsulated/public TDLS frames; `mwifiex_process_tdls_action_frame()` parses peer capabilities into `sta_ptr->tdls_cap`; `mwifiex_tdls_oper()` dispatches create/config/enable/disable link actions; auto-TDLS uses `auto_tdls_list`, `auto_tdls_timer`, RSSI thresholds, and `cfg80211_tdls_oper_request()`.
- Dependencies: pulls in WMM queues, 11n/11ac capability helpers, reorder cleanup, cfg80211 TDLS APIs, and station-list helpers from `util.c`.
- Integration role: TDLS sits across TX, RX, peer bookkeeping, and firmware config. RX path in `sta_rx.c` feeds TDLS action parsing; TX path marks TDLS packets.
- Risks: packet hold/restore mutates queues under spinlock and depends on skb data starting with peer MAC; list/queue interactions are subtle. Auto-TDLS RSSI formula uses `peer->rssi = nflr - snr`, so downstream code interprets “more negative is better” and logs `-rssi`; easy to misread. `mwifiex_disable_all_tdls_links()` iterates `sta_list` without an obvious list-safe variant while also causing state changes.
- Study notes: separate the two frame formats: encapsulated data-path TDLS frames vs public action frames. Peer capability caching in `sta_ptr->tdls_cap` is the key substrate for later enable/config logic.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/txrx.c`
- Purpose: generic TX/RX dispatch shared by STA and uAP, plus TX queue draining and completion handling.
- Important symbols/configuration: `mwifiex_handle_rx_packet()` maps RxPD BSS identity to `priv` and dispatches to STA/uAP RX handlers; `mwifiex_process_tx()` prepares a packet, sends or enqueues it, and normalizes completion cases; `mwifiex_process_tx_queue()` drains `adapter->tx_data_q`; `mwifiex_write_data_complete()` updates stats, queue state, and frees skb; `mwifiex_parse_tx_status_event()` matches firmware tx-status tokens back to pending mgmt/EAPOL skbs.
- Dependencies: BSS lookup helpers, STA/uAP TXPD/RX handlers, interface `host_to_card`, cfg80211 tx-status reporting, and WMM queue accounting.
- Integration role: common data-plane glue between protocol-specific code and bus/interface implementations.
- Risks: completion semantics depend on return-code conventions from bus drivers (`0`, `-EINPROGRESS`, `-EBUSY`, `-ENOSR`, `-1`); `mwifiex_parse_tx_status_event()` manually memmoves out a broadcast address inserted by the driver, so frame layout assumptions must stay exact.
- Study notes: `mwifiex_write_data_complete()` is the main place where per-packet stats and queue wakeups converge; many error paths funnel through it.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_cmd.c`
- Purpose: uAP command preparation and AP config translation from cfg80211 structures into firmware TLVs/HostCmds.
- Important symbols/configuration: `mwifiex_set_secure_params()` maps auth/WPA/WPA2/WEP settings into `mwifiex_uap_bss_param`; `mwifiex_set_ht_params()/mwifiex_set_vht_params()/mwifiex_set_tpc_params()` mine beacon IEs; `mwifiex_uap_bss_param_prepare()` serializes the large BSS-config TLV set; `mwifiex_uap_prepare_cmd()` is the main command dispatcher; `mwifiex_uap_set_channel()` derives band/channel/secondary-channel config and refreshes domain/power tables on band changes; `mwifiex_config_start_uap()` applies config then starts BSS.
- Dependencies: cfg80211 beacon/AP settings, 11n/11ac helpers, many firmware TLV structs, and `mwifiex_send_cmd()`.
- Integration role: main AP-side control-plane serializer before commands hit firmware.
- Risks: several size/accounting paths are manual TLV pointer arithmetic; `mwifiex_set_uap_rates()` copies from `rate_ie + 1`, which intentionally includes the IE payload immediately after the header but is easy to misread; `mwifiex_uap_bss_param_prepare()` has one suspicious size increment in the RTS block using `sizeof(struct host_cmd_tlv_frag_threshold)` rather than RTS type size.
- Study notes: the file is best read as two layers: cfg80211-to-`bss_cfg` translators, then `bss_cfg`-to-TLV serializers.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_event.c`
- Purpose: firmware event handling for AP mode.
- Important symbols/configuration: `mwifiex_check_uap_capabilities()` parses BSS-start TLVs to set `ap_11n_enabled`, `ap_11ac_enabled`, and WMM queue priorities; `mwifiex_process_uap_event()` handles STA assoc/deauth, BSS active/idle/start, BA/ADDBA/DELBA, TX status, power-save awake/sleep, scan/channel/radar events, and remain-on-channel expiry.
- Dependencies: cfg80211 station notifications, station-list management, 11n reorder/BA helpers, power-save helpers, tx-status parser, scan/11h/BT coexistence helpers.
- Integration role: AP-mode event demultiplexer from `adapter->event_cause/event_body/event_skb` into higher-level driver state changes and cfg80211 notifications.
- Risks: assoc-event parsing depends on firmware TLV layout in `event_body`; many cases mutate both cfg80211 state and internal station/BA state, so ordering matters. `EVENT_PS_AWAKE` has a dense nested path that conditionally sends a null packet and early-returns.
- Study notes: compare this with STA event handling elsewhere in the driver; this file shows the uAP-specific side effects most clearly.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/uap_txrx.c`
- Purpose: uAP-specific data forwarding, bridging, RX reorder handling, and AP TXPD construction.
- Important symbols/configuration: `mwifiex_handle_uap_rx_forward()` decides whether to forward packets upstack, clone/bridge them back into AP TX, or do both; `mwifiex_uap_queue_bridged_pkt()` reconstructs Ethernet headers, ensures headroom, marks `MWIFIEX_BUF_FLAG_BRIDGED_PKT`, updates per-sta stats, and queues to WMM; `mwifiex_process_uap_rx_packet()` validates UAP RxPD and optionally routes through reorder; `mwifiex_process_uap_txpd()` fills `struct uap_txpd`.
- Dependencies: WMM RA lists and queue accounting, station list, generic RX processing, 11n reorder, and generic TX completion.
- Integration role: AP data plane, especially intra-BSS forwarding and bridge-packet backpressure.
- Risks: bridge-packet pressure uses high/low thresholds with queue scavenging; queue cleanup walks RA lists under spinlock and may drop bridged packets to recover. Like STA RX, SNAP-to-Ethernet reconstruction depends on precise RxPD offsets and header assumptions.
- Study notes: there are two bridging styles here: `mwifiex_handle_uap_rx_forward()` for received raw firmware buffers and `mwifiex_uap_recv_packet()` for already-decoded Ethernet skbs.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.c`
- Purpose: USB bus driver: probe/disconnect, suspend/resume, firmware download, URB lifecycle, USB tx/rx aggregation, multi-port selection, and `mwifiex_if_ops` implementation.
- Important symbols/configuration: `mwifiex_usb_table` enumerates supported IDs; `mwifiex_usb_recv()` classifies CMD/EVENT/DATA by interface header and endpoint; RX/TX completion handlers resubmit URBs or complete packets; `mwifiex_usb_aggr_tx_data()` and `mwifiex_usb_prepare_tx_aggr_skb()` implement USB TX aggregation with timer-based flush; `mwifiex_prog_fw_w_helper()` downloads firmware blocks over the command/event endpoint; `usb_ops` wires bus callbacks into core.
- Dependencies: Linux USB core, adapter queues/state, common tx/rx completion paths, firmware-image loading flow, and power-save helpers (`mwifiex_enable_hs`, `mwifiex_cancel_hs`).
- Integration role: hardware transport implementation for USB variants of mwifiex, including pre-firmware-download boot state and runtime packet I/O.
- Risks: many asynchronous states interact: URB pending counters, `data_sent`, port `block_status`, suspend flags, and aggregation timers. Endpoint discovery in probe is permissive for `USB8XXX_FW_READY` devices. Firmware download logic assumes specific helper protocol and uses retries/CRC responses manually. `USB8997_DEFAULT_FW_NAME` is `mrvl/usbusb8997_combo_v4.bin`, which looks worth verifying.
- Study notes: mentally split into five areas: probe/register, runtime RX, runtime TX, suspend/resume, firmware download. The TX aggregation path is the most stateful part.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/usb.h`
- Purpose: USB-specific constants, device IDs, firmware filenames, transport structs, and firmware helper protocol layouts.
- Important symbols/configuration: VID/PIDs for 8766/8797/8801/8997; boot states `USB8XXX_FW_DNLD/READY`; URB and port counts; firmware names; `urb_context`, `usb_tx_data_port`, `usb_card_rec`; firmware helper structs `fw_header`, `fw_sync_header`, `fw_data`.
- Dependencies: shared `mwifiex_adapter`, Linux USB, skb/URB/timer primitives.
- Integration role: ABI boundary between `usb.c` and the rest of the driver; defines the bus-private card/port state layout.
- Risks: transport sizing knobs here directly shape aggregation and buffer behavior. The 8997 firmware filename string is visibly unusual and should be cross-checked if firmware loading fails.
- Study notes: `usb_card_rec` is the key per-device state object; `usb_tx_data_port` is the key per-out-endpoint state object.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.c`
- Purpose: mixed utility layer for debug-info export, firmware init/shutdown, management-frame parsing/indication, station-list bookkeeping, TDLS command gating, histogram tracking, DMA-aligned skb allocation, and fw-dump trigger.
- Important symbols/configuration: `items[]` is the debug-info field map used by `mwifiex_debug_info_to_buffer()`; `mwifiex_process_mgmt_packet()` strips proprietary framing/address4 and feeds cfg80211; `mwifiex_add_sta_entry()/mwifiex_del_sta_entry()/mwifiex_del_all_sta_list()` maintain `sta_list`; `mwifiex_is_send_cmd_allowed()` blocks commands during TDLS switching/off-channel; histogram helpers update `priv->hist_data`; `mwifiex_alloc_dma_align_buf()` allocates aligned skbs.
- Dependencies: cfg80211 MLME/mgmt RX APIs, station/TDLS structures, reorder/BA tables, adapter debug struct, and skb allocation primitives.
- Integration role: shared “glue” code used across STA, uAP, TDLS, and bus layers.
- Risks: `mwifiex_get_sta_entry()` assumes caller has appropriate locking in some paths but is also called under other wrappers; mgmt parsing mutates skb contents in place and depends on frame layout; debug buffer formatting uses raw offset tables and unaligned reads, so structure drift matters.
- Study notes: this file is important because many subsystems rely on it for the small but central primitives: mgmt indication, station lookup, TDLS gating, and aligned buffer allocation.

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/util.h`
- Purpose: small shared utility declarations/macros, especially skb control-block layout and debug-info offset helpers.
- Important symbols/configuration: `struct mwifiex_cb` overlays `skb->cb` with DMA mapping plus `mwifiex_rxinfo/txinfo`; `MWIFIEX_SKB_RXCB()` and `MWIFIEX_SKB_TXCB()` are the standard metadata accessors; `item_size/item_addr` and `adapter_item_size/adapter_item_addr` support `util.c` debug export; `le16_unaligned_add_cpu()` is a tiny unaligned helper.
- Dependencies: `sk_buff`, DMA types, and driver rx/tx-info structs defined elsewhere.
- Integration role: foundational header used throughout TX/RX and bus code for per-skb metadata access.
- Risks: `mwifiex_cb` must fit in `skb->cb`; only `MWIFIEX_SKB_RXCB()` enforces this with `BUILD_BUG_ON`, while TX accessor assumes the same invariant. Any growth in embedded info structs can silently break callers if the assertion is not kept representative.
- Study notes: this header explains how bus/core code pass BSS identity, flags, lengths, cookies, and DMA mappings alongside skbs without extra allocations.
