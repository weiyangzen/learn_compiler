# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/cmd.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/cmd.c`
Implements non-ACX wl18xx firmware commands: channel switch, smart-config start/stop/set-group-key, CAC start/stop, radar debug trigger, and DFS master restart. `wl18xx_cmd_channel_switch()` is the richest path: it converts cfg80211 channel-switch input into firmware band/channel fields, derives supported rates via common hw-op helpers, and respects P2P CCK restrictions. Integration role is supplying `wlcore_ops` implementations for DFS, channel management, and vendor smart-config features. Risks/study notes: group-key setter hard-requires a 16-byte key buffer; channel-switch band handling is strict and returns `-EINVAL` on unexpected bands.
