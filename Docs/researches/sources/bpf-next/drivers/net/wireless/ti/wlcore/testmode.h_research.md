# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.h

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/testmode.h`
- Purpose: header for the cfg80211 testmode entry point.
- Important symbols/configuration: declares `wl1271_tm_cmd(struct ieee80211_hw *, struct ieee80211_vif *, void *data, int len)`.
- Dependencies: includes `<net/mac80211.h>` for public wireless types.
- Integration role: used by `main.c` through `CFG80211_TESTMODE_CMD(wl1271_tm_cmd)` in `wl1271_ops`.
- Risks: interface is ABI-adjacent because it plugs directly into cfg80211 testmode dispatch.
- Study notes: minimal header; the meaningful ABI details live in `testmode.c` enums and nla policy.
