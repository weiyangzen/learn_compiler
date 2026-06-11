# Research: sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme_ext.h

Source group: `group-003349-ad2c148a9a70`
Grouped report: `Docs/researches/groups/group-003349-ad2c148a9a70_research.md`

## `sources/bpf-next/drivers/staging/rtl8723bs/include/rtw_mlme_ext.h`
- Purpose/role: lower-level MLME extension layer that drives frame exchange, site survey, association/auth state machines, channel plans, and CAM/key programming. Important structures are `mlme_ext_info`, `mlme_ext_priv`, `ss_res`, `rt_channel_plan*`, plus a large set of management-frame issue/handler functions and H2C command handlers.
- Risks/study: this header bridges parsed 802.11 state with hardware/firmware actions, so it has broad coupling to `wifi.h`, `rtw_cmd.h`, and HAL. Large enum/macro spaces here are effectively protocol-state ABI; review scan timers, channel-plan validity, and CAM management carefully.
