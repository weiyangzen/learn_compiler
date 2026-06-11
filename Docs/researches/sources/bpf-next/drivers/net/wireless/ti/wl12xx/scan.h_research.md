# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/scan.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/scan.h`
Defines wl12xx firmware scan command layouts: `basic_scan_params`, `basic_scan_channel_params`, `wl1271_cmd_scan`, and scheduled-scan config/start/stop structs. Important configuration limits include `WL12XX_MAX_CHANNELS_5GHZ` and `WL1271_SCAN_MAX_CHANNELS` from wlcore headers; fields are little-endian and `__packed`, so layout compatibility with firmware is critical. The API surface is the lower-driver scan hooks (`wl12xx_scan_start/stop`, sched-scan start/stop, completion callback) consumed from `wlcore_ops`. Study note: `wl1271_cmd_sched_scan_config` embeds separate 2 GHz/5 GHz/4 GHz channel arrays even though comments note 4 GHz is unsupported in this driver path.
