# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wmi.h

Source group: `group-002745-93b4d31b5abd`
Grouped report: `Docs/researches/groups/group-002745-93b4d31b5abd_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wmi.h`
Purpose: central ABI header for ath12k’s WMI control plane. It defines firmware-visible command/event layouts, TLV tags, service bits, parameter IDs, capability bitmaps, host-side argument structs, and the public WMI helper prototypes used by the rest of the driver.

Important symbols/configuration:
- Naming convention is explicit: `_cmd`/`_event` are on-wire FW ABI, `_arg` is host-only, `_params` is embedded payload.
- ABI-critical primitives: `struct wmi_cmd_hdr`, `struct wmi_tlv`, `__packed` structs, pervasive `__le32`, and custom signed little-endian `a_sle32`.
- Major enum namespaces:
  - `wmi_cmd_group`, `wmi_tlv_cmd_id`, `wmi_tlv_event_id`
  - `wmi_tlv_tag` for TLV discriminators
  - `wmi_tlv_service` for FW feature discovery
  - parameter enums for `pdev`, `vdev`, `peer`, scan, TWT, WoW, MLO, regulatory, spectral, stats.
- Capability/data-path structures: service ready events, MAC/PHY caps, regulatory caps, resource config, peer assoc, scan requests, WoW patterns/events, MLO link-control, TPC stats, RSSI dBm conversion info.
- Exported APIs at bottom cover the full lifecycle: init/service-ready, vdev/peer ops, scan, power save, WoW, offloads, TWT, spectral, regulatory, MLO, stats.

Dependencies:
- Kernel WLAN types from `mac80211.h`.
- ath12k-local transport/common definitions from `htc.h` and `cmn_defs.h`.
- Consumers depend on exact enum values and packed layout matching firmware.

Integration role:
- This is the contract layer between host driver code and firmware.
- `wow.c` directly uses WoW enums/limits (`WOW_*`, `WMI_VDEV_TYPE_*`, `wmi_pno_scan_req_arg`, `wmi_hw_data_filter_arg`, keepalive and offload definitions).
- The prototypes define the callable WMI surface for nearly every ath12k feature.

Risks:
- Very high ABI fragility: numeric IDs, TLV tags, and packed field order must stay synchronized with firmware.
- Mixed auto-incremented IDs plus hard-coded numeric holes make extension error-prone.
- Duplicate-looking MLO flag macro block appears twice with slightly different names (`LOGICAL_LINK_IDX_VALID` vs `LINK_ID_VALID` nearby), worth checking for accidental drift.
- Some legacy typos are part of ABI-facing names (`..._SHIT`), so cleanup is nontrivial.
- Host-only and FW-visible structs are adjacent; confusing them would silently corrupt messages.

Study notes:
- Read this as several subdomains: service discovery/init, vdev/peer setup, scan, WoW/offloads, regulatory, spectral/stats, MLO.
- Start from `wmi_service_ready_event`/`wmi_service_ready_ext*` to understand capability negotiation, then trace command structs used by the bottom-of-file function prototypes.
