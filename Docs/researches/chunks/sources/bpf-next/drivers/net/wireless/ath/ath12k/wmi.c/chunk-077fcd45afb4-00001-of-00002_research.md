## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wmi.c`

Partial chunk implements a large portion of the ath12k WMI host/firmware control plane: TLV parsing, command construction, service-ready capability ingestion, vdev/peer/scan/regulatory commands, event dispatch helpers, firmware stats extraction, DMA-ring capability handling, and several mac80211 integration callbacks.

Important symbols and configuration:
- `ath12k_wmi_tlv_hdr()`, `ath12k_wmi_tlv_cmd_hdr()`, `ath12k_wmi_tlv_iter()`, `ath12k_wmi_tlv_parse_alloc()` form the shared TLV ABI layer. `ath12k_wmi_tlv_policies[]` enforces minimum lengths for selected WMI tags.
- `ath12k_wmi_cmd_send()` wraps HTC transport submission with WMI tx-credit waiting and crash-flush handling.
- Command builders include management TX, vdev create/start/stop/up/down/delete, peer create/delete/assoc/params, scan start/stop/channel-list, key install, beacon/probe/FILS templates, TWT, OBSS/BSS color, regulatory country setup, BIOS SAR/GEO, ADDBA/DELBA, spectral scan, DMA-ring config, LRO config, and init/hw-mode setup.
- Service-ready parsing uses staged TLV state structs such as `ath12k_wmi_svc_rdy_ext_parse` and `ath12k_wmi_svc_rdy_ext2_parse`; it fills target caps, service bitmaps, hardware mode preference, MAC/PHY caps, regulatory caps, direct-buffer ring caps, EHT/MLO caps, and DBS/SBS frequency ranges.
- Event parsers handle ready/service-ready, vdev/peer responses, mgmt RX/TX completion, scan state, regulatory updates, 11d country changes, OBSS color collision, DFS radar, temperature, CSA switch count, stats, DMA buffer release, FILS discovery, and more. The chunk ends mid-`ath12k_probe_resp_tx_status_event()`.

Dependencies and integration:
- Kernel networking/mac80211 APIs: `ieee80211_*`, `cfg80211`, `nl80211`, SKB manipulation, RCU, spinlocks, completions, IDR, DMA mapping, workqueues.
- ath12k internal modules: `core`, `mac`, `hw`, `peer`, `p2p`, `debug`, `debugfs`, `testmode`, DP/HTC/direct-buffer logic, regulatory and thermal helpers.
- Firmware ABI depends heavily on WMI tag IDs, TLV sizes, little-endian fields, pdev/vdev IDs, and hardware-specific `hw_params` hooks.
- Integration role is central: this file translates mac80211/driver state into firmware WMI commands and translates firmware events back into mac80211 state changes, completions, stats, regulatory domains, scan lifecycle, and peer/vdev lifecycle.

Risks and sharp edges:
- Many parsers depend on repeated `WMI_TAG_ARRAY_STRUCT` ordering rather than explicit nested tag identity; firmware ABI ordering changes would break parsing.
- Length calculations are manual and often combine fixed structs, TLV headers, aligned payloads, and optional MLO sections; off-by-one or overflow mistakes would corrupt command buffers.
- Endianness is critical. Most fields use `cpu_to_le32()`/`le32_to_cpu()`, but mixed direct assignments should be reviewed carefully against struct types.
- Some returned parsed pointers reference SKB payload memory; callers must not retain them beyond event processing.
- `ath12k_wmi_set_bios_cmd()` returns `0` even if `ath12k_wmi_cmd_send()` fails, unlike nearby BIOS SAR/GEO helpers.
- `ath12k_wmi_send_scan_stop_cmd()` assigns `cmd->req_type = WMI_SCAN_STOP_ONE` without `cpu_to_le32()`, unlike other cases.
- Several warning paths free partial regulatory allocations only through later cleanup expectations; error handling around multi-array regulatory parsing is worth studying.
- Scan/event handlers are concurrency-sensitive: RCU, `data_lock`, completions, and state transitions must stay consistent with mac80211 expectations.

Study notes:
- Start with TLV helpers, then follow `ath12k_wmi_cmd_send()` and `ath12k_wmi_alloc_skb()`; nearly every command builder uses that pattern.
- Service-ready parsing is the boot capability path. Understanding `ath12k_service_ready_event()`, `ath12k_service_ready_ext_event()`, and `ath12k_service_ready_ext2_event()` explains how radios, bands, EHT, MLO, DBS/SBS, and direct-buffer support are discovered.
- Vdev and peer functions are the operational core for interface bring-up and station association.
- Scan and regulatory paths show how firmware events are reconciled with mac80211 state and country/channel rules.
- Firmware stats are parsed from packed TLV data into linked lists, then dumped via debug output; this is useful for understanding driver observability.
