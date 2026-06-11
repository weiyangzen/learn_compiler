# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/pm.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/pm.c`
- Power-management policy and runtime-PM wrappers. It decides whether suspend is allowed, implements “radio stays on” vs “radio off” suspend/resume flows, and exposes small runtime PM helpers used elsewhere.
- Important symbols: `wil_can_suspend()`, `wil_suspend()` / `wil_resume()`, `wil_suspend_keep_radio_on()`, `wil_suspend_radio_off()`, `wil_pm_runtime_allow/forbid/get/put()`.
- Depends on status bits, `mem_lock`, VIF iteration, TX/RX idle checks from `txrx_ops`, WMI suspend/resume, platform suspend/resume hooks, queue stop/wake helpers, and `main.c` up/down.
- Integration role is shared between PCI PM callbacks and any path that needs safe on-demand hardware access via runtime PM.
- Risks: suspend correctness is contingent on multiple asynchronous “idle” tests and NAPI synchronization. The keep-radio-on path also temporarily marks the device suspending while allowing existing state to drain, so race handling is subtle.
- Study notes: runtime suspend is intentionally denied for monitor mode, AP-like interfaces, active connect-in-progress, WMI-only firmware, and when platform suspend hooks are absent.
