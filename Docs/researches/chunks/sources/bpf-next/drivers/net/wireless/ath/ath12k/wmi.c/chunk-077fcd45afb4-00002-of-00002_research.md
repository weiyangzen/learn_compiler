## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wmi.c`

**Purpose:** This chunk implements late-stage ath12k WMI receive dispatch plus handlers for firmware events and command builders for WoW, PNO, GTK rekey, ARP/NS offload, MLO, TPC, RSSI/noise-floor conversion, radar simulation, and WMI attach/connect lifecycle.

**Important symbols/configuration:**
- `ath12k_wmi_op_rx()` is the central WMI event dispatcher after stripping `struct wmi_cmd_hdr`; it routes many `WMI_*_EVENTID` values to specialized handlers and frees the skb unless ownership is transferred.
- Event parsers use `ath12k_wmi_tlv_parse_alloc()` or `ath12k_wmi_tlv_iter()` with WMI tag IDs such as `WMI_TAG_P2P_NOA_EVENT`, `WMI_TAG_GTK_OFFLOAD_STATUS_EVENT`, `WMI_TAG_MLO_SETUP_COMPLETE_EVENT`, and RSSI/TPC tags.
- `CONFIG_ATH12K_DEBUGFS` gates TPC stats parsing/storage: `ath12k_wmi_process_tpc_stats()`, `ath12k_wmi_free_tpc_stats_mem()`, and helpers allocate per-event arrays and complete `ar->debug.tpc_complete`.
- Command builders allocate skbs with `ath12k_wmi_alloc_skb()`, populate TLV headers via `ath12k_wmi_tlv_cmd_hdr()` / `ath12k_wmi_tlv_hdr()`, endian-convert fields, then send through `ath12k_wmi_cmd_send()`.
- WMI attach/connect path: `ath12k_wmi_attach()`, `ath12k_wmi_pdev_attach()`, `ath12k_wmi_connect()`, `ath12k_connect_pdev_htc_service()`.

**Dependencies and integration role:**
- Integrates firmware WMI events with mac80211 and ath12k core state: P2P NoA, rfkill, WoW completion, GTK rekey notification, MLO setup completion, debugfs TPC stats, RSSI noise-floor updates.
- Depends on ath12k object lookup helpers under RCU, e.g. `ath12k_mac_get_ar_by_vdev_id()`, `ath12k_mac_get_arvif_by_vdev_id()`, and `ath12k_mac_get_ar_by_pdev_id()`.
- Uses kernel concurrency primitives: `rcu_read_lock()`, `spin_lock_bh()`, completions, and `queue_work()`.
- Uses cfg80211/mac80211-facing helpers such as `ieee80211_gtk_rekey_notify()`.
- HTC integration occurs through endpoint ops: RX completion maps to `ath12k_wmi_op_rx()`, TX completion to `ath12k_wmi_htc_tx_complete()`, credits to `ath12k_wmi_op_ep_tx_credits()`.

**Notable implementation details:**
- WoW wakeup parsing records `wake_reason`; page-fault events dump a bounded firmware-provided buffer after validating `pf_len`.
- GTK offload status converts replay counter from firmware little-endian to CPU, stores it, then reports big-endian replay counter to supplicant/mac80211.
- RSSI dBm conversion extracts packed signed noise-floor bytes per chain/subband, derives the minimum active-chain noise floor, combines it with temperature offset, and updates `ar->rssi_info`.
- PNO start command builds nested TLVs for configured SSIDs and one channel list using `pno->a_networks[0].channel_count`.
- ARP/NS offload emits fixed maximum NS/ARP tuple arrays plus optional extended NS tuples when IPv6 count exceeds `WMI_MAX_NS_OFFLOADS`.
- MLO commands include setup, ready, teardown, and active-link control with optional active/inactive vdev bitmaps and disallowed mode combinations.

**Risks and sharp edges visible in this chunk:**
- Many handlers assume firmware TLV layouts are exact; some validate fixed-param lengths, while others rely mainly on tag presence from the TLV parser.
- Several buffer sizes are computed from caller-provided counts, e.g. `ut->num_args`, `pno->uc_networks_count`, `pattern_len`, `num_partner_links`, `param->num_pwr_levels`; safety depends on upstream bounds in unavailable callers/struct definitions.
- `ath12k_wmi_connect()` ignores the return value from each `ath12k_connect_pdev_htc_service()` call inside the loop, so partial connection failure may not propagate from this visible code.
- TPC stats parsing allocates multiple buffers across sequenced events; invalid event ordering frees accumulated state, but correctness depends on `event_count` sequencing and `ar->debug.tpc_request`.
- Locking is mixed across RCU and spinlocks. State updates such as `arvif->rekey_data.replay_ctr` occur under RCU but without a visible per-arvif lock in this chunk.
- Some command fields are assigned without obvious endian helpers in visible code, e.g. MLO partner link IDs and teardown reason; this may be intentional if types are already little-endian, but that cannot be confirmed from the chunk.

**Study notes:**
- Start with `ath12k_wmi_op_rx()` to understand which firmware events enter this section and which handlers consume/free skbs.
- For ABI work, map each command/event struct to its TLV tag and check length/count validation around every variable-length array.
- For suspend/resume behavior, focus on WoW helpers: host wakeup indication, enable, wake event add/delete, bitmap pattern add/delete, PNO config, ARP/NS offload, GTK rekey, and keepalive.
- For Wi-Fi 7/MLO behavior, review the setup/ready/teardown flow and active-link command packing, especially force modes and bitmap arrays.
- For debugfs/TPC support, track the lifecycle from request command to multi-event parsing to `tpc_complete`, including cleanup on malformed or unexpected events.
