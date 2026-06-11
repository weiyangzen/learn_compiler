# Research: sources/bpf-next/drivers/net/wireless/st/cw1200/scan.c

Source group: `group-002912-9586cfbea51f`
Grouped report: `Docs/researches/groups/group-002912-9586cfbea51f_research.md`

## `sources/bpf-next/drivers/net/wireless/st/cw1200/scan.c`
- Implements hardware scan orchestration, including split-channel scans, output-power adjustment per channel group, timeout handling, and a direct-probe workaround that reuses the scan engine for raw probe requests.
- `cw1200_hw_scan()` prepares a probe-request template and seeds `priv->scan`; `cw1200_scan_work()` groups compatible channels, selects foreground/background mode, and issues `wsm_scan()`. Completion/failure callbacks convert firmware events into delayed-work driven cleanup.
- Depends on mac80211 scan request types, WSM scan/template APIs, queue lookups for direct probe, PM stay-awake logic, and shared join/power-save state.
- Integration role: this is the cfg80211/mac80211 scan path and also a workaround path for probe transmission that needs firmware scan machinery.
- Risks/study notes: the code contains multiple firmware workaround comments, especially around joined STA scans and P2P monitor mode. Lock ordering (`scan.lock` plus `conf_mutex` plus TX lock) is central to understanding scan/join interactions.
