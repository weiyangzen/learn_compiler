# Research: sources/bpf-next/drivers/usb/typec/mode_selection.c

Source group: `group-003461-b0b0e1f6f4fd`
Grouped report: `Docs/researches/groups/group-003461-b0b0e1f6f4fd_research.md`

## `sources/bpf-next/drivers/usb/typec/mode_selection.c`
- Purpose: priority-based alternate mode selection engine for a partner. It tries partner altmodes in order, handles timeout/failure, and tracks the currently active SVID.
- Important symbols/configuration: `struct mode_selection` owns the sorted `mode_list`, delayed work, timeout, and retry delay. `typec_mode_selection_start()` collects partner altmodes that implement `ops->activate`, sorts by `priority`, and schedules work. `typec_altmode_state_update()` is the callback altmode drivers use to report success/failure.
- Dependencies/integration: depends on partner altmode devices created by the Type-C class and on driver-provided `activate` callbacks. `partner->sel` in `struct typec_partner` is the attachment point.
- Risks: activation deliberately drops `sel->lock` around `device_for_each_child()` to avoid deadlock, so correctness depends on the mode list remaining stable. Only one active SVID is tracked. If a driver never calls `typec_altmode_state_update()`, the work item converts the attempt into `-ETIMEDOUT`.
- Study notes: this is policy, not discovery. It does not negotiate modes itself; it sequences already-registered partner altmodes.
