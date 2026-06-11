# Research: sources/bpf-next/include/uapi/linux/net_dropmon.h

Source group: `group-003875-fb570dcf50c2`
Grouped report: `Docs/researches/groups/group-003875-fb570dcf50c2_research.md`

## `sources/bpf-next/include/uapi/linux/net_dropmon.h`
- Purpose: Drop monitor netlink UAPI for configuring drop alerts and receiving packet-drop summaries or per-packet reports.
- Important symbols/deps: Message payloads `net_dm_config_msg`, `net_dm_alert_msg`, `net_dm_user_msg`; commands `NET_DM_CMD_*`; attrs `NET_DM_ATTR_*`; alert mode enum and nested port/stats attrs.
- Integration/risk/study notes: Two styles of ABI coexist: old fixed structs and newer attribute-based netlink messages; `net_dm_drop_point.pc[8]` stores a raw program counter footprint, so consumers need external symbolization.
