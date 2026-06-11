# Research: sources/bpf-next/drivers/bus/mhi/host/pm.c

Source group: `group-001078-1bae7b28f568`
Grouped report: `Docs/researches/groups/group-001078-1bae7b28f568_research.md`

## `sources/bpf-next/drivers/bus/mhi/host/pm.c`
- Purpose: MHI host power/state machine implementation, including legal PM transitions, boot/power-up sequencing, mission-mode entry, suspend/resume to M3, shutdown, SYS_ERR handling, dev-wake assertion, and deferred transition work processing.
- Important symbols: `dev_state_transitions[]` is the authoritative PM transition table checked by `mhi_tryset_pm_state()`. `mhi_ready_state_transition()` programs MMIO once the device advertises READY. `mhi_pm_st_worker()` serializes higher-level transitions such as PBL/SBL/mission mode/disable/sys-error. `mhi_async_power_up()` initializes wake hooks, enables IRQs, and seeds the first transition. `mhi_pm_suspend()` / `mhi_pm_resume()` implement M3 entry/exit.
- Dependencies: relies on `main.c` helpers for register access, ringing doorbells, device creation/destruction, reset of channel state, and client notification; depends on controller-specific wake/runtime callbacks injected during registration.
- Integration role: this file coordinates everything time-dependent and asynchronous. It is the bridge between raw device-reported states/events and the Linux-visible lifecycle of controller/channel devices.
- Risks: PM state is encoded as single-bit values, and transition legality is enforced against that encoding; accidental multi-bit states would break `find_last_bit` logic. Several paths temporarily drop locks and wait for async completion, so stale IRQ/tasklet activity is explicitly quiesced during shutdown/sys-error handling. Suspend/resume correctness depends on `dev_wake` and `pending_pkts` counters staying balanced.
- Study notes: distinguish `dev_state` (device MHI protocol state like `M0/M3/READY`) from `pm_state` (host-side policy state). Also note the two shutdown variants: destroying child devices vs keeping them across platform suspend/hibernate.
