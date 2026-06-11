# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-tlv.h

Source group: `group-002727-c8eb34e99c4a`
Grouped report: `Docs/researches/groups/group-002727-c8eb34e99c4a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi-tlv.h`

Defines the ath10k TLV-flavored WMI firmware ABI surface: command IDs, event IDs, parameter enums, service-bit mappings, and the packed wire structs used to exchange control/data with firmware. This is primarily a protocol contract header, not behavior code.

- Purpose:
  Exposes the numeric protocol namespace for TLV WMI (`wmi_tlv_grp_id`, `wmi_tlv_cmd_id`, `wmi_tlv_event_id`, `wmi_tlv_tag`, `wmi_tlv_service`) and the payload layouts for many commands/events such as service-ready, scan, peer/vdev/pdev config, WOW/NLO, TDLS, stats, beacon/probe templates, and management TX/RX.

- Important symbols/configuration:
  `WMI_TLV_CMD()` / `WMI_TLV_EV()` derive command/event bases from group IDs by shifting the group into bits 12+.
  `WMI_RSRC_CFG_FLAG_TX_ACK_RSSI` and `WMI_TLV_FLAG_MGMT_BUNDLE_TX_COMPL` are feature bits exposed to firmware.
  `enum wmi_tlv_service` is split into base services `< 128` and extended services `>= 128`; the comment documents that extended flags arrive in `WMI_TLV_SERVICE_AVAILABLE_EVENT`.
  `WMI_TLV_EXT_SERVICE_IS_ENABLED`, `SVCMAP`, `wmi_tlv_svc_map()`, and `wmi_tlv_svc_map_ext()` translate firmware-advertised TLV service bits into the driver’s generic `WMI_SERVICE_*` bitmap.
  `struct wmi_tlv` is the generic TLV container: 16-bit length, 16-bit tag, flexible-array value.
  Nearly all transport structs are `__packed`, signaling strict on-wire layout requirements.

- Dependencies visible here:
  Includes `<linux/bitops.h>` and relies on kernel bit helpers like `BIT`, `GENMASK`, `FIELD_GET`, `__set_bit`.
  Uses endianness-qualified kernel integer types (`__le16`, `__le32`, `__le64`) and DMA/kernel types (`dma_addr_t`).
  References many externally defined symbols/types not present in this file, including `WMI_SERVICE_IS_ENABLED`, `WMI_SERVICE_*`, `struct wmi_mac_addr`, `struct wmi_ssid`, `struct wmi_start_scan_common`, `struct wmi_wmm_params`, `WMI_TDLS_MAX_SUPP_OPER_CLASSES`, and `struct ath10k`.

- Integration role:
  This header is the ABI backbone for ath10k TLV WMI encode/decode paths. Callers use the enums to select firmware opcodes/tags and must serialize/parse the packed structs exactly as declared here. `ath10k_wmi_tlv_attach(struct ath10k *ar)` suggests a registration/ops hookup point where TLV-specific behavior is bound into the driver.

- Risks:
  ABI fragility is high: reordered enum values, changed struct packing, or width mismatches would silently break host/firmware compatibility.
  Several fields are explicitly “not used yet”, “reserved”, or sparsely documented (`dg_type`, some pdev IDs); consumers must preserve values carefully.
  Service mapping is easy to get wrong because base and extended service bitmaps use different offsets/length semantics.
  Flexible-array payload structs (`wmi_tlv`, beacon/probe info, diagnostic items) require strict bounds checking by parsers.
  The file mixes legacy and newer protocol generations in one namespace, so feature-gating by advertised service/tag support is critical.

- Study notes:
  Read this file in layers: first group/cmd/event enums, then `wmi_tlv_tag`, then service mapping helpers, then packed payload structs.
  For protocol bring-up, `wmi_tlv_svc_rdy_ev`, `wmi_tlv_rdy_ev`, `wmi_tlv_resource_config`, and `wmi_tlv_init_cmd` are the core handshake structures.
  For capability negotiation, track `wmi_tlv_service`, `WMI_TLV_EXT_SERVICE_IS_ENABLED`, and the mapping helpers together.
  For stats/rate decoding, note the explicit bitfield helpers around `last_*_rate_code` and peer duration high-bit handling.
  For sleep/offload features, WOW/NLO/TDLS sections are self-contained clusters with their own enums and payload families.
