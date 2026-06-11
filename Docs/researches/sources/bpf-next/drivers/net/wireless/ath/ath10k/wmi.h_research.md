# Research: sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.h

Source group: `group-002728-4d038dc4c265`
Grouped report: `Docs/researches/groups/group-002728-4d038dc4c265_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath10k/wmi.h`
- Purpose: primary ath10k host/firmware ABI header for WMI. It defines wire-format commands, events, feature bitmaps, per-firmware-version ID spaces, packed structs, helper conversion routines, and the driver-facing function prototypes used to build/send/parse WMI messages.
- Important symbols:
  - `struct wmi_cmd_hdr`, `WMI_CMD_HDR_*`: common command header layout.
  - `enum wmi_service` plus `enum wmi_10x_service`, `enum wmi_main_service`, `enum wmi_10_4_service`: advertised firmware capabilities for different firmware families.
  - `wmi_service_name()`, `WMI_SERVICE_IS_ENABLED`, `WMI_EXT_SERVICE_IS_ENABLED`, `wmi_*_svc_map()`: capability bitmap decoding and normalization into the driver’s canonical service map.
  - Large command/event ID enums: `enum wmi_cmd_id`, `enum wmi_event_id`, `enum wmi_10x_cmd_id`, `enum wmi_10_2_cmd_id`, `enum wmi_10_4_cmd_id` and matching event enums. These are the core ABI contract points.
  - Resource/init structs: `wmi_service_ready_event`, `wmi_ready_event`, `wmi_resource_config*`, `wmi_init_cmd*`, `wmi_host_mem_chunks`.
  - Operational payloads: scan (`wmi_start_scan_*`, `wmi_scan_event`), management RX/TX, PHY error/radar, pdev/vdev/peer config, stats structs, WOWLAN enums/limits, TDLS, PNO, TPC, spectral.
  - Public helpers/prototypes at the end: attach/connect/send APIs, event handlers, serializer/deserializer helpers, and stats formatting hooks.
- Dependencies/configuration:
  - Includes `linux/types.h` and `linux/ieee80211.h`.
  - Relies heavily on Linux endian types (`__le32`, `__be32`) and packed-layout rules.
  - Comments explicitly require WMI structs to use only `u32` fields on the wire, no C bitfields, and host-side correctness/validation responsibility.
- Integration role:
  - Acts as the stable boundary between ath10k core/mac/wmi code and multiple firmware branches (`main`, `10.x`, `10.2`, `10.4`).
  - `wow.c` depends on its WOW constants (`WOW_*`, `WOW_MIN_PATTERN_SIZE`, `WMI_SERVICE_WOW`, `struct wmi_pno_scan_req`, string helpers).
  - The function prototypes show this header is not passive documentation; it defines the full WMI subsystem surface used by runtime code.
- Risks:
  - Very high ABI fragility: nearly every struct is `__packed` and endian-sensitive.
  - Cross-version duplication is easy to drift; the file already warns that new `enum wmi_service` entries must also be added to `wmi_service_name()`.
  - Service mapping logic is subtle, especially `WMI_EXT_SERVICE_IS_ENABLED`, which compensates for firmware using only part of each bitmap word.
  - Several host-side “arg” structs use native `bool`/host pointers and are not wire format; mixing them up with WMI payload structs would be a bug.
- Study notes:
  - Read in layers: service discovery/init, ID spaces, common config structs, then feature areas like scan/stats/WOW.
  - Track firmware-family-specific variants carefully; many concepts exist in multiple incompatible layouts.
  - The bottom-of-file prototypes are a good map of which structures are actually serialized or parsed by the driver.
