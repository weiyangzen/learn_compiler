# Chunk Research: chunk_1d6f776ada5a_0002

Source: `sources/linux/drivers/net/wireless/ath/ath11k/wmi.c`  
Line range: 9187-10143

## Scope

This chunk covers the tail of a dbglog configuration sender followed by WMI attach/connect setup, Wake-on-WLAN command encoders, PNO/NLO offload command generation, ARP/NS and GTK rekey offload encoders, BIOS SAR/GEO table commands, station keepalive command generation, and a 6 GHz country-code-extension support predicate.

## APIs And Entry Points

- `ath11k_wmi_connect(struct ath11k_base *ab)` connects each advertised HTC WMI endpoint by calling `ath11k_connect_pdev_htc_service(ab, i)`. It rejects an endpoint count larger than `ab->hw_params.max_radios`.
- `ath11k_wmi_pdev_attach(struct ath11k_base *ab, u8 pdev_id)` initializes `ab->wmi_ab.wmi[pdev_id].wmi_ab` and refreshes `ab->wmi_ab.ab`.
- `ath11k_wmi_attach(struct ath11k_base *ab)` attaches pdev 0, initializes `ab->wmi_ab.preferred_hw_mode`, and initializes `service_ready` and `unified_ready` completions.
- `ath11k_wmi_detach(struct ath11k_base *ab)` iterates WMI endpoints through the local `ath11k_wmi_pdev_detach()` helper and frees direct-buffer-ring capabilities with `ath11k_wmi_free_dbring_caps(ab)`.
- `ath11k_wmi_hw_data_filter_cmd()` sends `WMI_HW_DATA_FILTER_CMDID` for a vdev. When disabling it sends an all-ones hardware filter bitmap.
- WoW entry points include `ath11k_wmi_wow_host_wakeup_ind()`, `ath11k_wmi_wow_enable()`, `ath11k_wmi_wow_add_wakeup_event()`, `ath11k_wmi_wow_add_pattern()`, `ath11k_wmi_wow_del_pattern()`, and `ath11k_wmi_wow_config_pno()`.
- Static PNO helpers `ath11k_wmi_op_gen_config_pno_start()` and `ath11k_wmi_op_gen_config_pno_stop()` return prepared skbs or `ERR_PTR(-ENOMEM)`.
- Static offload helpers `ath11k_wmi_fill_ns_offload()` and `ath11k_wmi_fill_arp_offload()` append TLV arrays into an skb buffer and advance the caller-owned pointer.
- `ath11k_wmi_arp_ns_offload()` serializes `arvif->arp_ns_offload` into `WMI_SET_ARP_NS_OFFLOAD_CMDID`.
- `ath11k_wmi_gtk_rekey_offload()` sends enable/disable GTK offload material from `arvif->rekey_data`; `ath11k_wmi_gtk_rekey_getinfo()` requests GTK offload status.
- `ath11k_wmi_pdev_set_bios_sar_table_param()` and `ath11k_wmi_pdev_set_bios_geo_table_param()` send BIOS SAR/GEO pdev tables.
- `ath11k_wmi_sta_keepalive()` sends `WMI_STA_KEEPALIVE_CMDID`, optionally including ARP response parameters.
- `ath11k_wmi_supports_6ghz_cc_ext()` returns whether firmware advertises `WMI_TLV_SERVICE_REG_CC_EXT_EVENT_SUPPORT` and the radio state says `ar->supports_6ghz`.

The exported functions are declared in `wmi.h` and are called from `core.c`, `wow.c`, and `mac.c`. The PNO and ARP/NS filler helpers are private to this chunk.

## Control Flow

Most functions follow the same command-sender pattern: compute a fixed or composite TLV length, allocate an skb with `ath11k_wmi_alloc_skb()`, fill `skb->data` with a packed WMI command and trailing TLVs, call `ath11k_wmi_cmd_send()`, free the skb on send failure, and return the send status.

Initialization flow is separate. `ath11k_wmi_attach()` attaches pdev 0 first, sets a default `preferred_hw_mode` of `WMI_HOST_HW_MODE_MAX`, conditionally forces `WMI_HOST_HW_MODE_SINGLE` for single-pdev multi-RXDMA hardware, and prepares two completions that later service-ready handling relies on. `ath11k_wmi_connect()` then connects one HTC service per WMI endpoint.

WoW configuration is split into small commands. Wake events use `event_bitmap = 1 << event`; bitmap wake patterns build a `WMI_TAG_WOW_ADD_PATTERN_CMD` followed by one bitmap pattern array and several empty pattern-type arrays; deletion sends only vdev, pattern id, and `WOW_BITMAP_PATTERN`.

PNO start generation constructs `WMI_TAG_NLO_CONFIG_CMD` with start flags, dwell/period/cycle parameters, optional passive-scan and MAC randomization flags, an array of `nlo_configured_parameters`, and one channel list. PNO stop is a minimal command with `WMI_NLO_CONFIG_STOP`. The public `ath11k_wmi_wow_config_pno()` chooses start versus stop from `pno_scan->enable` and sends both via `WMI_NETWORK_LIST_OFFLOAD_CONFIG_CMDID`.

ARP/NS offload assembly writes base NS tuples, ARP tuples, and optional extended NS tuples when `offload->ipv6_count > WMI_MAX_NS_OFFLOADS`. The NS helper has two modes: base mode always reserves `WMI_MAX_NS_OFFLOADS` tuples and starts at index 0; extended mode reserves only the extra tuple count and starts at index `WMI_MAX_NS_OFFLOADS`.

GTK rekey offload has three opcodes encoded in the same command structure: enable copies KCK/KEK/replay counter material, disable sends only a disable flag, and getinfo sends a request-status flag. The getinfo path is expected to pair with the GTK status event parser in an earlier chunk.

## State And Data Ownership

- `ab->wmi_ab` is the central WMI state touched here. Attach sets back-pointers, preferred hardware mode, and completions; detach releases db-ring capability allocations.
- `ab->htc.wmi_ep_count` decides how many pdev WMI handles are connected or detached.
- `ar->wmi`, `ar->ab`, and `ar->pdev->pdev_id` provide command routing and pdev identity for most WMI commands.
- `arvif->vdev_id` identifies the firmware vdev for WoW, ARP/NS, GTK, and keepalive commands.
- `arvif->arp_ns_offload` is populated outside this chunk by mac-layer IPv4/IPv6 address tracking and consumed here when WoW ARP/NS offload is enabled or disabled.
- `arvif->rekey_data` is populated by the mac80211 GTK rekey callback and consumed here for GTK offload.
- `pno_scan` carries converted cfg80211 scheduled-scan/PNO state from `wow.c`; this chunk serializes it without validating all array bounds.
- SKB ownership transfers to `ath11k_wmi_cmd_send()` on success. On failure each sender frees the skb locally.

## Dependencies

This chunk depends on WMI constants, packed command structures, and public prototypes in `wmi.h`, including TLV tags, command IDs, WoW event/pattern enums, PNO structures, ARP/NS tuple structures, GTK opcodes, BIOS SAR constants, and keepalive method values. It depends on `core.h` for `struct ath11k_base`, `struct ath11k`, `struct ath11k_vif`, `struct ath11k_arp_ns_offload`, and `struct ath11k_rekey_data`.

Runtime dependencies include:

- `ath11k_wmi_alloc_skb()` and `ath11k_wmi_cmd_send()` from earlier in `wmi.c`.
- `ath11k_ce_byte_swap()` for CE-endian formatting of variable byte buffers and key/address material.
- `ath11k_connect_pdev_htc_service()` for WMI endpoint connection.
- `ath11k_wmi_free_dbring_caps()` for detach cleanup.
- Kernel helpers/macros such as `FIELD_PREP`, `BIT`, `roundup`, `test_bit`, `ether_addr_copy`, `cpu_to_le64`, `IS_ERR_OR_NULL`, and skb allocation/free APIs.
- Callers in `wow.c` hold higher-level WoW sequencing, event selection, wakeup completion waits, and NLO cleanup; callers in `mac.c` provide SAR table contents, keepalive arguments, IPv6 NS data, and GTK key material.

## Risks And Edge Cases

- Lines 9187-9220 are only the tail of a preceding dbglog function. The function name, allocation, and input validation are outside this chunk, so full dbglog semantics cannot be established here.
- `ath11k_wmi_connect()` returns `-1` instead of a conventional negative errno when endpoint count exceeds `max_radios`.
- `ath11k_wmi_pdev_attach()` validates against `ab->hw_params.max_radios`, while `ath11k_wmi_pdev_detach()` validates against `MAX_RADIOS`; the two bounds are related but not identical in this chunk.
- `ath11k_wmi_wow_add_wakeup_event()` uses `(1 << event)`. Callers in `wow.c` iterate events below `WOW_EVENT_MAX`, but this function itself does not guard against an out-of-range enum value or a shift wider than `int`.
- `ath11k_wmi_wow_add_pattern()` copies `pattern_len` bytes into fixed 148-byte buffers and byte-swaps `roundup(pattern_len, 4)` bytes. The direct caller checks the max pattern size, but this function has no local length validation.
- PNO start generation sizes the channel-list TLV from `pno->a_networks[0].channel_count` and the SSID array from `pno->uc_networks_count`. It assumes prior conversion bounded both fields and assumes at least network index 0 is meaningful.
- In `ath11k_wmi_fill_ns_offload()`, extended mode computes `offload->ipv6_count - WMI_MAX_NS_OFFLOADS`; callers only use extended mode after checking that count is larger, but the helper itself does not defend against underflow if reused incorrectly.
- ARP/NS offload serializes addresses when `enable` is true but still emits tuple headers and reserved tuple slots when disabled. Firmware is expected to interpret absent valid flags as disabled tuples.
- GTK offload copies KCK with `sizeof(cmd->kck)` but byte-swaps it using `GTK_OFFLOAD_KEK_BYTES`. These constants are both 16 in the visible header, but the naming mismatch is fragile if sizes diverge.
- BIOS SAR/GEO table commands allocate aligned trailing array lengths but only copy the actual SAR bytes; reserved bytes are left as allocated skb contents unless `ath11k_wmi_alloc_skb()` zeroes them in an earlier chunk.
- `ath11k_wmi_sta_keepalive()` always appends an ARP-response TLV even for non-ARP keepalive methods; non-ARP methods leave ARP payload fields at allocation defaults.
- `ath11k_wmi_supports_6ghz_cc_ext()` is a lightweight predicate and does not prove that subsequent regulatory event handling paths are active or complete.

## Unresolved Cross-Chunk References

- The start of the dbglog configuration function precedes this range; the local variables and callers for the code at lines 9187-9220 are unresolved in this chunk.
- `ath11k_wmi_cmd_send()`, `ath11k_wmi_alloc_skb()`, and event parser paths, including GTK status handling and WoW wakeup events, are defined in earlier portions of `wmi.c`.
- Service-ready and unified-ready completion users are outside this range; this chunk only initializes the completions.
- `ath11k_wmi_free_dbring_caps()` and the db-ring capability allocation lifecycle are outside this range.
- The conversion and validation of cfg80211 WoW/PNO patterns into `struct wmi_pno_scan_req` and pattern buffers lives in `wow.c`, outside the source file chunk.
- Population of `arvif->arp_ns_offload` and `arvif->rekey_data` is in mac-layer callbacks, not in this chunk.
- BIOS SAR table construction and service gating occur in `mac.c`; this chunk only serializes and sends the WMI commands.
