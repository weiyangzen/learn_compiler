# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.c

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.c`
- Purpose: wl12xx-specific firmware command builders for NVS/INI radio and general parameters plus channel switch.
- Important symbols/config: `wl1271_cmd_general_parms()`, `wl128x_cmd_general_parms()`, `wl1271_cmd_radio_parms()`, `wl128x_cmd_radio_parms()`, and `wl1271_cmd_ext_radio_parms()` marshal calibration/config data from `wl->nvs` and platform clocks into test commands. `wl12xx_cmd_channel_switch()` packages mac80211 CSA state for firmware.
- Dependencies/integration: depends on wlcore command APIs, NVS structure definitions from unseen headers, and private config in `struct wl12xx_priv`.
- Risks/study notes: heavy reliance on `wl->nvs` contents means format compatibility is critical. The code mutates in-memory NVS FEM manufacturer based on firmware reply, so later logic depends on command round-trips, not just original file contents.
