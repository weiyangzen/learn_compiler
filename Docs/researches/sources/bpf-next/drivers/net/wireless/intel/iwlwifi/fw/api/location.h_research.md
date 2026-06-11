# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/location.h

Source group: `group-002805-13f50682cd15`
Grouped report: `Docs/researches/groups/group-002805-13f50682cd15_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/fw/api/location.h`
Defines the firmware-facing ABI for Wi-Fi location/FTM/ToF features: command IDs, request/response payloads, responder configuration, CSI debug transport, and statistics. This is a pure wire-format header with heavy versioning.

- Purpose: models the full location command group, from `TOF_RANGE_REQ_CMD`/`TOF_CONFIG_CMD`/`TOF_RESPONDER_CONFIG_CMD` to notifications like `TOF_RANGE_RESPONSE_NOTIF`, `CSI_CHUNKS_NOTIFICATION`, and `TOF_RESPONDER_STATS`.
- Important symbols: versioned initiator request structs (`iwl_tof_range_req_cmd_v5` through `_v13`, plus current `iwl_tof_range_req_cmd`), per-AP request entries (`iwl_tof_range_req_ap_entry_v2` through current), responder config structs (`iwl_tof_responder_config_cmd_v6` through current), dynamic config structs, status enums (`iwl_tof_entry_status`, `iwl_tof_response_status`), and rate/bandwidth/location-security enums.
- Configuration model: many fields are validity-gated by bitmaps such as `iwl_tof_responder_cmd_valid_field`; feature bits in `iwl_initiator_ap_flags` and `iwl_tof_responder_cfg_flags` select ASAP/non-TB/TB/secure-LTF/PMF/LMR/calibration behavior. Newer versions fold more state into packed fields like `format_bw`, NDP parameter bytes, PN counters, BSS color, band, and timing windows.
- Dependencies: uses Linux types and WLAN constants from `<linux/ieee80211.h>`, `<linux/if_ether.h>`, and `rs.h` for antenna/rate flag masks such as `RATE_MCS_ANT_AB_MSK`. Security-related sizes depend on `IEEE80211_CCMP_PN_LEN`.
- Integration role: this is the contract between driver and firmware for ranging sessions, secure 11az measurements, AP responder mode, and CSI/MCSI diagnostics. Driver code must select the struct version that matches firmware API support and serialize exactly packed little-endian fields.
- Risks/study notes: very high ABI drift risk. Multiple structs share similar names but different layouts; several comments note reused or changed versions, and one comment typo labels v9 responder config as `_VER_8`. Watch duplicated semantic fields across versions (`burst_period`, `beacon_interval`, `bss_color`, NDP params), mixed `u16` vs `__le16`, flexible array payloads, and packed bitfield encodings like `format_bw` and embedded total-LTF positions.
