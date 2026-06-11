# Research: sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_EdcaTurboCheck.c

Source group: `group-003347-0eeb4e107b02`
Grouped report: `Docs/researches/groups/group-003347-0eeb4e107b02_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/hal/odm_EdcaTurboCheck.c`
Implements EDCA turbo heuristics. It selects uplink/downlink EDCA parameter sets based on AP vendor (`assoc_AP_vendor`), wireless mode, and current traffic direction, then writes `REG_EDCA_BE_PARAM`; it also restores the AP-provided BE parameter when turbo should be disabled. Important symbols are `ODM_EdcaTurboInit`, `odm_EdcaTurboCheck`, and `odm_EdcaTurboCheckCE`. Dependencies: traffic counters from `dvobj->traffic_stat`, association metadata from `mlme_ext_info`, `hal_com_data->AcParam_BE`, and IOT peer enums. Integration role: MAC-layer QoS tuning subroutine called from ODM watchdog. Risks/study notes: `bbtchange` and `biasonrx` are hardcoded false here, so only a subset of intended policy is active; AP-vendor tables are entirely magic constants.
