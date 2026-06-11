# Research: sources/bpf-next/drivers/net/wireless/ath/wcn36xx/smd.c

Source group: `group-002768-47e8524a1834`
Grouped report: `Docs/researches/groups/group-002768-47e8524a1834_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wcn36xx/smd.c`
- Purpose: implements the WCN36xx control-plane transport over `rpmsg`, building HAL request/response messages for firmware lifecycle, scan, BSS/STA setup, key management, power save, WoWLAN/offload, BA sessions, stats, and async indications.
- Important symbols/config: large hardcoded startup TLV tables `wcn36xx_cfg_vals` / `wcn3680_cfg_vals`; message helpers `INIT_HAL_MSG*`, `PREPARE_HAL_BUF`, `put_cfg_tlv_u32`; version/RF-specific split paths for STA/BSS config (`*_v0` vs `*_v1`, `RF_IRIS_WCN3680`, `wcn36xx_is_fw_version(...)`); indication dispatch via `wcn36xx_smd_rsp_process()` and `wcn36xx_ind_smd_work()`.
- Dependencies/integration: tightly coupled to `struct wcn36xx`, `hal.h` message layouts, mac80211/cfg80211 station and vif state, and `rpmsg_send`; all synchronous command paths serialize on `wcn->hal_mutex` and reuse `wcn->hal_buf`.
- Risks/study notes: many firmware-specific magic values and fixed buffer assumptions; `wcn36xx_smd_update_cfg()` ignores `put_cfg_tlv_u32()` failure; async indication handling copies messages into queued allocations while sync replies overwrite the shared `hal_buf`; several paths mix legacy/v1 structs and hardcoded firmware-version gates, so protocol compatibility is a primary reading focus.
