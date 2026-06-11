# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/scan.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/scan.c`
Implements wl18xx scan submission and stop paths with a single richer firmware scan command format rather than wl12xx’s explicit multi-state active/passive sequence. `wl18xx_scan_send()` builds `wl18xx_cmd_scan_params`, derives per-band channel sets via `wlcore_set_scan_chan_params()`, optionally lowers probe rate to OFDM 6 Mbps on `no_cck`, builds per-band probe templates, and sends `CMD_SCAN`; scheduled scan reuses the same command format with periodic-cycle fields and report thresholds. Integration role is the wl18xx implementation behind `wlcore_ops.scan_start/stop` and scheduled-scan hooks, with completion signaled from mailbox event handling. Risks/study notes: code warns but does not fail on `req->n_ssids > 1`; scheduled-scan interval arithmetic truncates into `__le16`; DFS channels share the 5 GHz template path.
