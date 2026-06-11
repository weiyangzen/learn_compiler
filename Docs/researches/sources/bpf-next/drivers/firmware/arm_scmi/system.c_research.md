# Research: sources/bpf-next/drivers/firmware/arm_scmi/system.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/system.c`
- Purpose: SCMI System Power protocol event support; this file provides notification enablement/report decoding rather than imperative power-control ops.
- Important symbols: protocol version `0x20001`, command `SYSTEM_POWER_STATE_NOTIFY`, `struct scmi_system_info`, `scmi_system_request_notify()`, `scmi_system_fill_custom_report()`, and `system_protocol_events`.
- Dependencies/integration/risk/study notes: paired with `scmi_power_control.c`, which is the consumer of these notifications. It infers graceful-timeout support from major version >= 2 and conditionally expects a shorter payload otherwise. Risk is strict payload-size validation: mismatched server payload sizing causes the report to be dropped.
