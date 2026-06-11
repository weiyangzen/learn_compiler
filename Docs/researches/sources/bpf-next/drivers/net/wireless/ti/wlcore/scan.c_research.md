# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.c

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.c`
- Purpose: scan state machine support for immediate and scheduled scans, including completion handling and channel parameter construction.
- Important symbols/configuration: `wl1271_scan_complete_work()` finalizes scan state, restores probe-request template when associated, and triggers recovery on failed scan. `wlcore_set_scan_chan_params()` and `wlcore_scan_get_channels()` build firmware channel lists with dwell times from `wl->conf.scan` or `wl->conf.sched_scan`.
- Dependencies: uses runtime PM, mac80211 active-interface iteration, firmware command helpers, and `wl->ops->scan_start` / sched-scan command path.
- Integration role: `main.c` invokes `wlcore_scan()` from hw-scan hooks and sched-scan helpers through `wl->ops`; this file owns common scan bookkeeping in `wl->scan`.
- Risks: scan completion work assumes `wl->scan_wlvif` remains valid until cleanup; recovery and interface teardown paths must reset scan state carefully. Passive/active/DFS classification is driven from channel flags and requested SSIDs, so misclassification changes regulatory behavior.
- Study notes: the channel packing logic separates 2.4 active/passive, 5 GHz passive/DFS/active, and counts “passive-active” channels 12-14 specially.
