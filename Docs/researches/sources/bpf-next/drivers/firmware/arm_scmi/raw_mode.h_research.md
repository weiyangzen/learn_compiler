# Research: sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.h

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.h`
- Purpose: small public header for raw mode queue IDs and lifecycle/reporting entry points.
- Important symbols: queue enum (`SCMI_RAW_REPLY_QUEUE`, `SCMI_RAW_NOTIF_QUEUE`, `SCMI_RAW_ERRS_QUEUE`), `scmi_raw_mode_init()`, `scmi_raw_mode_cleanup()`, `scmi_raw_message_report()`, `scmi_raw_error_report()`.
- Dependencies/integration/risk/study notes: includes `common.h` and acts as the bridge between SCMI core RX paths and raw-mode instrumentation; queue indices are ABI-like within this subsystem because `raw_mode.c` uses them to map debugfs files.
