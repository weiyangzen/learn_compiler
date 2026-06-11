# Research: sources/bpf-next/drivers/firmware/arm_scmi/scmi_power_control.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/scmi_power_control.c`
- Purpose: SCMI SystemPower consumer driver translating SCMI system-power notifications into orderly poweroff/reboot or suspend behavior.
- Important symbols: `struct scmi_syspower_conf`, state machine `SCMI_SYSPOWER_IDLE/IN_PROGRESS/REBOOTING`, `scmi_userspace_notifier()`, `scmi_request_graceful_transition()`, `scmi_request_forceful_transition()`, reboot notifier and delayed timeout work.
- Dependencies/integration/risk/study notes: integrates as an `scmi_driver` for `SCMI_PROTOCOL_SYSTEM`, acquires protocol support via `devm_protocol_acquire`, and registers an SCMI event notifier. Risks include intentionally ignoring forceful platform notifications, single-transition semantics after first valid event, and timeout-driven forced actions if userspace orderly shutdown stalls.
