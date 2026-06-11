# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_HWConfig.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_HWConfig.c`
Handles RX PHY-status decoding and dispatches BB/RF configuration blob application. It converts PHY reports into RSSI/EVM/CFO/signal-quality values, updates per-station smoothed RSSI state, and exposes `ODM_ConfigRFWithHeaderFile`, `ODM_ConfigRFWithTxPwrTrackHeaderFile`, and `ODM_ConfigBBWithHeaderFile` to consume generated hardware-image tables. Dependencies: `phy_status_rpt_8192cd_t`, `dm_odm_t`, `sta_info->rssi_stat`, and generated `ODM_ReadAndConfig_MP_*` functions from included hardware-image headers. Integration role: bridge between raw RX descriptors / generated register tables and ODM runtime state. Risks/study notes: rate-specific PHY parsing is branchy and hardware-format-sensitive; smoothing logic updates only when `bssid_match` and `to_self`/beacon conditions hold.
