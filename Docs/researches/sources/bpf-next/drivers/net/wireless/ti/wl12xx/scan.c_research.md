# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/scan.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/scan.c`
Implements wl12xx immediate scan and scheduled-scan control around firmware `CMD_SCAN`, `CMD_TRIGGER_SCAN_TO`, `CMD_STOP_SCAN`, `CMD_CONNECTION_SCAN_CFG`, and periodic scan start/stop commands. The core logic is `wl1271_get_scan_channels()` plus the recursive state machine `wl1271_scan_stm()`, which walks 2.4 GHz active/passive then optional 5 GHz active/passive phases, selecting per-channel dwell times from `wl->conf.scan` and tracking progress with `wl->scan.scanned_ch`. It depends on cfg80211 scan request structures, wlcore helpers such as `wl12xx_cmd_build_probe_req()`, `wl1271_cmd_send()`, `wl1271_tx_min_rate_get()`, `wlcore_set_scan_chan_params()`, and mac80211 workqueue completion. Risks/study points: scan completion is driven indirectly by firmware events plus delayed work; `WL1271_NOTHING_TO_SCAN` is a control sentinel, not an error; role selection switches to `dev_role_id` for P2P management; all packed command payloads here are firmware ABI sensitive.
