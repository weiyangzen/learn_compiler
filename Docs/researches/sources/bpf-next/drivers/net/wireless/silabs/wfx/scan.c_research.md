# Research: sources/bpf-next/drivers/net/wireless/silabs/wfx/scan.c

Source group: `group-002911-c85f525e97d8`
Grouped report: `Docs/researches/groups/group-002911-c85f525e97d8_research.md`

## `sources/bpf-next/drivers/net/wireless/silabs/wfx/scan.c`
- Purpose: scan and remain-on-channel orchestration using firmware scan commands and mac80211 async completion callbacks.
- Important symbols: `update_probe_tmpl()`, `send_scan_req()`, `wfx_hw_scan_work()`, `wfx_hw_scan()`, `wfx_cancel_hw_scan()`, `wfx_remain_on_channel_work()`, and related helpers. Depends on template-frame MIBs and HIF scan commands.
- Integration/risk/study notes: firmware scan is serialized under `scan_lock` and reuses the scan machinery for ROC. Risks are timeout/retry heuristics, chunking channels by shared power/NO_IR properties, and interaction with join-in-progress resets. Study with `sta.c` because scan suppresses other traffic and filtering.
