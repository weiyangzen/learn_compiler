# Research: sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.c

Source group: `group-002921-69f983e03bf1`
Grouped report: `Docs/researches/groups/group-002921-69f983e03bf1_research.md`

## `sources/bpf-next/drivers/net/wwan/iosm/iosm_ipc_pm.c`
- Purpose: implements modem/host power-management coordination, including device sleep notifications, host sleep state transitions, HPDA doorbell gating, and active-wait handling.
- Important symbols: `ipc_pm_signal_hpda_doorbell`, `ipc_pm_trigger`, `ipc_pm_wait_for_device_active`, `ipc_pm_prepare_host_sleep`, `ipc_pm_prepare_host_active`, `ipc_pm_dev_slp_notification`, `ipc_pm_init`.
- Dependencies/integration: called by protocol and PCIe suspend/resume paths; fires doorbells through macros from `pm.h` and uses completions to synchronize active transitions.
- Risks: multiple interacting state machines (`host_pm_state`, `ap_state`, `cp_state`, `pm_cond`) make correctness highly order-dependent; pending HPDA updates are deferred under some sleep states, so missed wakeups or stuck completions can stall data flow.
- Study notes: treat `ipc_pm_trigger()` as the state transition core; read it together with protocol suspend/resume wrappers and PM-related IRQ handling.
