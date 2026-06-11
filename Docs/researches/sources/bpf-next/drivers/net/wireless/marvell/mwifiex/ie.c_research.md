# Research: sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ie.c

Source group: `group-002828-6590b7c5efaf`
Grouped report: `Docs/researches/groups/group-002828-6590b7c5efaf_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/mwifiex/ie.c`
- Purpose: manages UAP management IEs stored in firmware, including auto-allocation of IE indices, tail IE filtering, vendor-specific IE extraction, and deletion of previously installed IEs.
- Important symbols/configuration: `mwifiex_ie_index_used_by_other_intf()`, `mwifiex_ie_get_autoidx()`, `mwifiex_update_autoindex_ies()`, `mwifiex_update_uap_custom_ie()`, `mwifiex_set_mgmt_ies()`, `mwifiex_del_mgmt_ies()`, and subtype masks like `MGMT_MASK_BEACON`, `MGMT_MASK_PROBE_RESP`, `MGMT_MASK_ASSOC_RESP`.
- Dependencies: uses `struct mwifiex_ie`, `struct mwifiex_ie_list`, `MAX_MGMT_IE_INDEX`, `MWIFIEX_AUTO_IDX_MASK`, `MWIFIEX_DELETE_MASK`, and `mwifiex_send_cmd(..., HostCmd_CMD_UAP_SYS_CONFIG, ..., UAP_CUSTOM_IE_I, ...)`. It also depends on cfg80211 helpers such as `cfg80211_find_vendor_ie()`.
- Integration role: bridges cfg80211 beacon/probe/assoc IE inputs to firmware-managed custom IE slots. It also keeps per-interface `priv->mgmt_ie[]` mirrored with firmware state and prevents deleting an index still referenced by another interface.
- Risks: `mwifiex_set_mgmt_beacon_data_ies()` ignores return values from `mwifiex_update_vs_ie()`, so allocation/validation errors can be silently lost until later. In `mwifiex_update_uap_custom_ie()`, probe/assoc indices are recovered via raw `*((u16 *)pos)` instead of endian-safe conversion, which is fragile on big-endian or strict-alignment systems.
- Study notes: tail parsing intentionally skips many standard IEs because firmware regenerates them from BSS config; only “extra” IEs and WPA vendor IE are forwarded. Deletion is encoded by setting `mgmt_subtype_mask = MWIFIEX_DELETE_MASK` and `ie_length = 0`.
